# CLAUDE.md — MVVM (Model-View-ViewModel), Kotlin / Android / Jetpack Compose

> Every new file in this repo MUST follow this document. Part A = MVVM rules. Part B = shared core (network, security, models, user). Part C = how Claude works here.
>
> Stack: Kotlin, Jetpack Compose, Coroutines + Flow, Hilt, Retrofit + OkHttp, kotlinx.serialization, Room (optional), Navigation Compose.

# PART A: MVVM PRESENTATION RULES

## A1. Roles

| Layer | Owns | Must NOT |
|---|---|---|
| **Model** | Domain data classes, enums, rules (Part B4) | import Android/Compose, know about ViewModels |
| **View** | `@Composable` screens. Render `UiState`, forward user intents as lambdas | contain business logic, call repositories, launch network coroutines, hold a `Context` for logic |
| **ViewModel** | Screen state + screen logic. Calls Repository / UseCase interfaces. Exposes `StateFlow<UiState>` and one-off events | reference `Context`, `Activity`, `View` or any `@Composable`, call Retrofit/Room directly, call another ViewModel |

Data flow: `Composable intent -> ViewModel -> Repository/UseCase -> ViewModel updates StateFlow -> Composable recomposes`.

## A2. Folder structure

One Gradle module (`app`) by default. Split into `:core:*` and `:feature:*` modules only when the team grows; keep the same package names.

```
app/src/main/java/com/company/project/
├── App.kt                          (@HiltAndroidApp)
├── MainActivity.kt                 (@AndroidEntryPoint, hosts NavHost)
├── navigation/
│   ├── AppNavHost.kt
│   └── Destinations.kt
├── di/                             (NetworkModule, SecurityModule, RepositoryModule ...)
├── core/
│   ├── config/AppConfig.kt
│   ├── network/                    (see B2)
│   ├── security/                   (see B3)
│   ├── database/                   (Room DB, DAOs, entities)
│   ├── logging/Logger.kt
│   ├── designsystem/               (theme/, components/)
│   └── util/
├── domain/
│   ├── model/                      (User.kt, AuthToken.kt ...)
│   ├── repository/                 (UserRepository.kt interfaces)
│   └── usecase/                    (optional: LoginUseCase.kt ...)
├── data/
│   ├── repository/                 (UserRepositoryImpl.kt)
│   └── mapper/                     (UserMapper.kt)
└── feature/
    ├── login/
    │   ├── LoginScreen.kt
    │   ├── LoginViewModel.kt
    │   └── LoginUiState.kt
    └── profile/
        ├── ProfileScreen.kt
        ├── ProfileViewModel.kt
        ├── ProfileUiState.kt
        └── components/ProfileHeader.kt
app/src/test/java/com/company/project/      (unit tests, fakes/)
app/src/androidTest/java/com/company/project/ (Compose UI tests)
```

Rules:
- Group by FEATURE. Each feature = `<F>Screen` + `<F>ViewModel` + `<F>UiState` (+ small composables in `components/`).
- Shared UI goes to `core/designsystem/components/`.

## A3. Naming

- `<Feature>Screen`, `<Feature>ViewModel`, `<Feature>UiState`, `<Feature>Event` (one-off events), `<Feature>Route` (stateful wrapper).
- One ViewModel per screen. Child composables receive plain values + lambdas, never the ViewModel.

## A4. State modelling

ONE source of truth per screen:

```kotlin
sealed interface ProfileUiState {
    data object Loading : ProfileUiState
    data class Content(val user: User, val editedFirstName: String, val isSaving: Boolean = false) : ProfileUiState
    data object Empty : ProfileUiState
    data class Error(@StringRes val messageRes: Int) : ProfileUiState
}
```

- No scattered booleans (`isLoading`, `hasError`, `isEmpty`) that can contradict each other.
- One-off events (navigate, show snackbar) go through a `Channel<ProfileEvent>` exposed as `Flow`, not through state.

## A5. ViewModel template

```kotlin
@HiltViewModel
class ProfileViewModel @Inject constructor(
    private val userRepository: UserRepository,
    private val session: SessionManager,
) : ViewModel() {

    // Output (read by the Screen)
    private val _uiState = MutableStateFlow<ProfileUiState>(ProfileUiState.Loading)
    val uiState: StateFlow<ProfileUiState> = _uiState.asStateFlow()

    private val _events = Channel<ProfileEvent>(Channel.BUFFERED)
    val events: Flow<ProfileEvent> = _events.receiveAsFlow()

    init { load() }

    // Intents (called by the Screen)
    fun load() {
        _uiState.value = ProfileUiState.Loading
        viewModelScope.launch {
            userRepository.fetchProfile()
                .onSuccess { _uiState.value = ProfileUiState.Content(it, editedFirstName = it.firstName) }
                .onFailure { _uiState.value = ProfileUiState.Error(ErrorMessageMapper.messageRes(it)) }
        }
    }

    fun onFirstNameChange(value: String) {
        _uiState.update { s -> if (s is ProfileUiState.Content) s.copy(editedFirstName = value) else s }
    }

    fun onSaveClick() { /* validate -> repository.updateProfile -> update state / send event */ }

    fun onLogoutClick() {
        viewModelScope.launch {
            userRepository.logout()
            _events.send(ProfileEvent.NavigateToLogin)
        }
    }
}

sealed interface ProfileEvent { data object NavigateToLogin : ProfileEvent }
```

ViewModel rules:
- `@HiltViewModel`, constructor injection of interfaces only.
- Mutable state is `private`; expose read-only `StateFlow`. The Screen changes state only by calling intent functions.
- Coroutines only in `viewModelScope`. Never `GlobalScope`.
- No `android.*` UI imports, no `Context`. Use `@StringRes` ids for text; if a `Context` is truly needed, inject an abstraction (`ResourceProvider`).
- Use `SavedStateHandle` for navigation arguments and process-death state.
- ViewModels never talk to each other. Shared state goes through a service/repository (e.g. `SessionManager`).

## A6. View (Composable) template

```kotlin
@Composable
fun ProfileRoute(
    onNavigateToLogin: () -> Unit,
    viewModel: ProfileViewModel = hiltViewModel(),
) {
    val state by viewModel.uiState.collectAsStateWithLifecycle()
    LaunchedEffect(Unit) {
        viewModel.events.collect { event ->
            when (event) { ProfileEvent.NavigateToLogin -> onNavigateToLogin() }
        }
    }
    ProfileScreen(
        state = state,
        onRetry = viewModel::load,
        onFirstNameChange = viewModel::onFirstNameChange,
        onSave = viewModel::onSaveClick,
        onLogout = viewModel::onLogoutClick,
    )
}

@Composable
fun ProfileScreen(
    state: ProfileUiState,
    onRetry: () -> Unit,
    onFirstNameChange: (String) -> Unit,
    onSave: () -> Unit,
    onLogout: () -> Unit,
    modifier: Modifier = Modifier,
) {
    when (state) {
        ProfileUiState.Loading -> LoadingView(modifier)
        ProfileUiState.Empty -> EmptyView(modifier)
        is ProfileUiState.Error -> ErrorView(stringResource(state.messageRes), onRetry, modifier)
        is ProfileUiState.Content -> ProfileForm(state, onFirstNameChange, onSave, onLogout, modifier)
    }
}
```

View rules:
- Split every screen into a stateful `<F>Route` (gets the ViewModel, collects state/events) and a stateless `<F>Screen` (pure function of state + lambdas). Previews and UI tests use `<F>Screen` only.
- Collect with `collectAsStateWithLifecycle()`.
- Composables are small (< ~150 lines); extract components.
- Every composable that emits UI takes `modifier: Modifier = Modifier` as the first optional parameter.
- No `if` logic that encodes business rules. Put it in the ViewModel as state.
- Navigation is triggered by events from the ViewModel and executed by the NavHost lambdas, never by the ViewModel holding a `NavController`.
- Add `@Preview` for each `<F>Screen` state that matters (content, loading, error).

## A7. NEW FILE CHECKLIST (MVVM)

| You are creating | Put it in | Name | Must follow |
|---|---|---|---|
| A new screen | `feature/<f>/` | `<F>Screen.kt` + `<F>ViewModel.kt` + `<F>UiState.kt` | A4, A5, A6 |
| A destination | `navigation/` | entry in `Destinations.kt` + `AppNavHost.kt` | A6 |
| A reusable UI piece | `core/designsystem/components/` | `<Thing>.kt` | no ViewModel dependency |
| A shared data class | `domain/model/` | noun | B4 |
| A new API call | Retrofit interface in `core/network/`, method in Repository | `<Domain>Api` | B2, B7 |
| Cross-repository business rule | `domain/usecase/` | `<Verb><Noun>UseCase` | B7 |
| Anything with tokens/secrets | `core/security/` | `<Thing>Service` | B3 |

Then: add `Fake<Repo>` + `<F>ViewModelTest`, bind in a Hilt module, build, run tests.

## A8. ViewModel testing

- Use `MainDispatcherRule` (sets `Dispatchers.Main` to a `StandardTestDispatcher`), inject a fake repository, call the intent, assert the `uiState` sequence with Turbine (`Loading` then `Content` or `Error`).
- One test per state transition and per validation rule. Assert one-off events from `events`.

---

# PART B: SHARED CORE (identical in every Kotlin template)

These layers sit under the presentation layer. They never import Android UI classes (`Activity`, `Fragment`, `View`, `Composable`) and never know which pattern the screens use.

## B1. Layer map and dependency direction

```
Presentation (pattern layer)  ->  Domain / Repository  ->  Network | Storage | Security
```

- Dependencies point DOWN only. A lower layer never imports or references a higher one.
- Presentation never calls Retrofit, OkHttp, Room DAOs, `SharedPreferences` or `DataStore` directly. It only talks to a Repository or Service interface.
- Every cross-layer dependency is an `interface`, injected through the constructor (Hilt `@Inject constructor`).

## B2. Network layer (`core/network/`)

| File | Responsibility |
|---|---|
| `ApiService.kt` | Retrofit interfaces, one per domain (`UserApi`, `AuthApi`). `suspend` functions only |
| `NetworkModule.kt` | Hilt module that builds `OkHttpClient`, `Retrofit`, `Json` and the API interfaces |
| `AuthInterceptor.kt` | adds `Authorization: Bearer <token>` when the request is marked as authenticated |
| `TokenAuthenticator.kt` | OkHttp `Authenticator`: on 401 refreshes the token ONCE, retries, else ends the session |
| `NetworkError.kt` | one sealed class for every network failure in the app |
| `SafeApiCall.kt` | `suspend fun <T> safeApiCall(block: suspend () -> T): Result<T>` mapping exceptions to `NetworkError` |
| `NetworkMonitor.kt` | connectivity (`ConnectivityManager.NetworkCallback`) behind an interface, exposed as `Flow<Boolean>` |
| `dto/` | `@Serializable` request/response classes, suffix `Dto`. Never used by UI |

Rules:
- Use Retrofit + OkHttp + kotlinx.serialization (or Moshi; pick one project-wide and do not mix).
- No URL strings outside the Retrofit interfaces. Base URL, timeouts and API version come from `AppConfig` (B6), which reads `BuildConfig`.
- Always `suspend` functions or `Flow`. No `Call.enqueue` callbacks, no RxJava in new code.
- Network calls run on `Dispatchers.IO`, injected as `@IoDispatcher CoroutineDispatcher` (never hard-code `Dispatchers.IO` inside classes).
- DTO -> domain Model mapping happens in the Repository (`fun UserDto.toDomain(): User`), never in ViewModels, Presenters, Activities or Composables.
- `HttpLoggingInterceptor` only in debug builds, level `HEADERS` at most, with `redactHeader("Authorization")`. Never log bodies with tokens or personal data.

Skeleton:

```kotlin
sealed class NetworkError(message: String? = null) : Exception(message) {
    data object NoConnection : NetworkError()
    data object Timeout : NetworkError()
    data object Unauthorized : NetworkError()
    data object Forbidden : NetworkError()
    data object NotFound : NetworkError()
    data class Server(val code: Int) : NetworkError()
    data object Serialization : NetworkError()
    data object CertificatePinning : NetworkError()
    data class Unknown(val origin: Throwable? = null) : NetworkError()
}

interface UserApi {
    @GET("v1/me")
    suspend fun me(): UserDto

    @PATCH("v1/me")
    suspend fun updateMe(@Body body: UpdateUserRequestDto): UserDto
}

suspend fun <T> safeApiCall(block: suspend () -> T): Result<T> = try {
    Result.success(block())
} catch (e: CancellationException) {
    throw e                                   // never swallow coroutine cancellation
} catch (e: HttpException) {
    Result.failure(
        when (e.code()) {
            401 -> NetworkError.Unauthorized
            403 -> NetworkError.Forbidden
            404 -> NetworkError.NotFound
            else -> NetworkError.Server(e.code())
        }
    )
} catch (e: SocketTimeoutException) {
    Result.failure(NetworkError.Timeout)
} catch (e: SSLPeerUnverifiedException) {
    Result.failure(NetworkError.CertificatePinning)
} catch (e: IOException) {
    Result.failure(NetworkError.NoConnection)
} catch (e: SerializationException) {
    Result.failure(NetworkError.Serialization)
}
```

## B3. Security layer (`core/security/`)

| File | Responsibility |
|---|---|
| `SecureStorage.kt` | `SecureStorage` interface + implementation backed by Android Keystore (AES-GCM key in Keystore, ciphertext in DataStore) |
| `TokenStore.kt` | `TokenProvider` interface: access token, refresh token, expiry. Backed by `SecureStorage` only |
| `CertificatePinning.kt` | OkHttp `CertificatePinner` built from pins in `AppConfig` (plus `network_security_config.xml`) |
| `BiometricAuthenticator.kt` | `BiometricPrompt` behind an interface |
| `CryptoService.kt` | encrypt/decrypt sensitive local data with a Keystore key |
| `SessionManager.kt` | owns login state and the current `User` as `StateFlow<User?>`; clears everything on logout |
| `IntegrityChecker.kt` | (optional) Play Integrity API / root checks |

Rules:
- Tokens, passwords, API secrets and personal data are stored only through `SecureStorage`. NEVER in plain `SharedPreferences`, plain DataStore, Room without encryption, logs, or source code. (`EncryptedSharedPreferences` is deprecated; do not add it to new code.)
- No secrets committed to the repo. Keys come from `local.properties` / CI environment variables -> `BuildConfig` fields, and real secrets stay on the backend. Read them only through `AppConfig`.
- Passwords are never stored, never logged, never kept in a model after the request is sent.
- Cleartext traffic disabled (`android:usesCleartextTraffic="false"`, `network_security_config.xml`). HTTPS only.
- Pinning failures map to `NetworkError.CertificatePinning` and are never silently ignored.
- `android:allowBackup="false"` (or backup rules that exclude secure files).
- Logout = clear tokens + clear `SessionManager.currentUser` + clear user-scoped caches/Room tables + navigate to the login graph with the back stack cleared.
- Sensitive screens set `WindowManager.LayoutParams.FLAG_SECURE`.
- R8/ProGuard enabled for release builds.
- Biometric auth is a convenience gate on top of stored credentials, not a replacement for server auth.

Skeleton:

```kotlin
interface SecureStorage {
    suspend fun put(key: String, value: String)
    suspend fun get(key: String): String?
    suspend fun remove(key: String)
    suspend fun clear()
}

interface TokenProvider {
    suspend fun accessToken(): String?
    suspend fun refreshToken(): String?
    suspend fun save(token: AuthToken)
    suspend fun clear()
}

interface SessionManager {
    val currentUser: StateFlow<User?>
    val isLoggedIn: Boolean
    suspend fun startSession(user: User, token: AuthToken)
    suspend fun updateUser(user: User)
    suspend fun endSession()
}
```

## B4. Model layer (`domain/model/`)

- Domain models are `data class`es with `val` properties only. No Android imports, no networking, no persistence calls inside.
- Immutable. Change a value with `copy(...)`.
- Computed properties for derived values (`fullName`, `isExpired`). No side effects.
- Three shapes, never mixed: `XxxDto` (network), `XxxEntity` (Room), `Xxx` (domain). Repositories map between them with extension functions in `data/mapper/`.
- Never use `Any`, `Map<String, Any>`, or `!!` in models.
- Nullable only when the data is truly optional in the domain.
- Enums for fixed sets (`UserRole`, `AccountStatus`) with an `UNKNOWN` fallback used when mapping unknown values.

## B5. User object (`domain/model/User.kt`, `domain/model/AuthToken.kt`)

`User` is the single representation of the logged-in person across the app.

```kotlin
data class User(
    val id: String,
    val email: String,
    val firstName: String,
    val lastName: String,
    val phone: String?,
    val avatarUrl: String?,
    val role: UserRole,
    val status: AccountStatus,
    val createdAt: Instant,
) {
    val fullName: String get() = "$firstName $lastName"
}

enum class UserRole { ADMIN, MEMBER, GUEST, UNKNOWN;
    companion object { fun from(raw: String?) = entries.firstOrNull { it.name.equals(raw, true) } ?: UNKNOWN }
}

enum class AccountStatus { ACTIVE, SUSPENDED, PENDING_VERIFICATION, UNKNOWN }

data class AuthToken(
    val accessToken: String,
    val refreshToken: String,
    val expiresAt: Instant,
) {
    fun isExpired(now: Instant = Instant.now()): Boolean = !now.isBefore(expiresAt)
    override fun toString() = "AuthToken(expiresAt=$expiresAt)"   // never print tokens
}
```

Rules:
- Exactly one `User` type. Never create `UserModel2`, `UserInfo`, `Profile` duplicates.
- The current user is owned by `SessionManager` only. Others READ it through `SessionManager.currentUser`; they never keep their own copy as truth.
- `User` never contains the password or tokens. Tokens live in `AuthToken` + `TokenProvider`.
- `UserDto.toDomain()` and `UserEntity.toDomain()` live in `data/mapper/UserMapper.kt`.
- Updating a user = Repository call -> new `User` -> `SessionManager.updateUser()` -> screens collect the new value.

## B6. Error handling, logging, config

- One `NetworkError`, plus a small `AppError` sealed class for non-network failures (validation, storage, security). Repositories translate lower errors; presentation only sees user-safe messages via `ErrorMessageMapper` (string resources).
- Never show raw `exception.message` to users.
- Repositories return `Result<T>` (or a project `Outcome<T>`; pick one). They never throw to the UI, and they always rethrow `CancellationException`.
- Logging through a `Logger` wrapper (Timber in debug only). Redact tokens, emails and phone numbers. No `println`/`Log.d` in committed code.
- `AppConfig` (`core/config/`): base URL, API version, timeouts, certificate pins, feature flags, read from `BuildConfig` per build type/flavor (debug / staging / release). No magic strings elsewhere.

## B7. Repositories (the only door to data)

```kotlin
interface UserRepository {
    suspend fun login(email: String, password: String): Result<User>
    suspend fun fetchProfile(): Result<User>
    suspend fun updateProfile(user: User): Result<User>
    suspend fun logout()
}

class UserRepositoryImpl @Inject constructor(
    private val api: UserApi,
    private val authApi: AuthApi,
    private val session: SessionManager,
    private val tokens: TokenProvider,
    @IoDispatcher private val io: CoroutineDispatcher,
) : UserRepository {
    override suspend fun fetchProfile(): Result<User> = withContext(io) {
        safeApiCall { api.me().toDomain() }.onSuccess { session.updateUser(it) }
    }
    // login / updateProfile / logout: call API -> map DTO -> update session -> return Result
}
```

- One Repository per domain (User, Orders, Payments). Interface `<Domain>Repository` in `domain/repository/`, implementation `<Domain>RepositoryImpl` in `data/repository/`.
- The Repository decides remote vs cache (Room as single source of truth for offline-first features). Presentation never knows which.
- Business rules that span repositories go in a use case: `domain/usecase/<Verb><Noun>UseCase.kt` with one `operator fun invoke`.

## B8. Dependency injection (`di/`)

- Hilt. `@HiltAndroidApp` on `App`, `@AndroidEntryPoint` on Activities/Fragments, `@HiltViewModel` on ViewModels.
- Modules: `NetworkModule`, `SecurityModule`, `DatabaseModule`, `RepositoryModule` (`@Binds` interface -> impl), `DispatcherModule` (qualifiers `@IoDispatcher`, `@DefaultDispatcher`).
- Graph: `AppConfig` -> `SecureStorage` -> `TokenProvider` -> `SessionManager` -> `OkHttpClient` -> `Retrofit` -> APIs -> Repositories -> UseCases.
- No manual singletons (`object` holding state), no service locators, no global mutable state.

## B9. Testing rules (all patterns)

- Unit-test the logic layer of every feature (ViewModel / Presenter / UseCase) with fakes of Repository interfaces. JUnit + `kotlinx-coroutines-test` (`runTest`, `StandardTestDispatcher`) + Turbine for Flows. MockK only where a fake is impractical.
- Network: test Retrofit interfaces and `safeApiCall` with `MockWebServer`. Never hit a real server in unit tests.
- Security: test `TokenProvider` with an in-memory `FakeSecureStorage`.
- UI: Compose UI tests / Espresso for critical flows only (login, checkout).
- Name tests `` `methodName - condition - expected` `` (backtick names) or `methodName_condition_expected`; pick one project-wide.
- Fakes live in `src/test/.../fakes/` and are named `Fake<Interface>`.

## B10. Absolute prohibitions

- No `!!`, no unchecked `as` casts, no `lateinit` except Hilt field injection in Android entry points (Activities/Fragments).
- No `GlobalScope`, no `runBlocking` in production code. Use `viewModelScope` / `lifecycleScope` / injected scopes.
- No business logic in Activities, Fragments or Composables.
- No networking, storage or Keystore calls outside `core/` + `data/`.
- No secrets, tokens or passwords in code, logs, plain preferences or analytics.
- No duplicate model types for the same concept.
- No file over ~300 lines. Split by responsibility.
- No new third-party dependency without stating why and asking first. Versions go in `gradle/libs.versions.toml` only.

---

# PART C: HOW CLAUDE MUST WORK IN THIS REPO

1. Before writing any file, decide its layer using the tables above. If you cannot name the layer, stop and ask.
2. Create it in the exact package/folder the Structure section prescribes, with the exact naming rule.
3. Reuse existing types (`User`, `NetworkError`, `safeApiCall`, Repositories, design-system components). Search before creating anything new.
4. Show the full set of files you will create (path + one-line purpose) before generating a new feature, then create them.
5. After creating files: run `./gradlew assembleDebug testDebugUnitTest lint` (or the project's equivalent), fix errors and warnings, and report which layer rules you applied.
6. If a request would break a rule here (for example "call Retrofit directly from the Activity"), do not do it. Explain the rule and implement the compliant version instead.
7. Never modify `core/network` or `core/security` behavior as a side effect of a feature task. Propose the change separately.
