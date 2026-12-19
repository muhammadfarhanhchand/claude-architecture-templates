# CLAUDE.md — MVP (Model-View-Presenter), Kotlin / Android Views (XML + ViewBinding)

> Every new file in this repo MUST follow this document. Part A = MVP rules. Part B = shared core (network, security, models, user). Part C = how Claude works here.
>
> Stack: Kotlin, Android Views with XML layouts + ViewBinding, Fragments, Coroutines, Hilt, Retrofit + OkHttp, kotlinx.serialization, Navigation Component.
> Use this template for existing XML/View-based apps. For new Compose apps use the Kotlin MVVM template instead.

# PART A: MVP PRESENTATION RULES

## A1. Roles

| Layer | Owns | Must NOT |
|---|---|---|
| **Model** | Domain data classes, enums, rules (Part B4) | import Android, know about Presenters |
| **View** | `Fragment` (or `Activity`) implementing `<F>Contract.View`. PASSIVE: shows what it is told, forwards events | decide anything, call repositories, format data, hold business state |
| **Presenter** | All screen logic. Calls Repository / UseCase interfaces. Tells the View what to render through `<F>Contract.View` | import `android.*` UI classes, hold a `Context`, know concrete Fragment classes, outlive the View's lifecycle with a strong reference |

Data flow: `View event -> Presenter -> Repository -> Presenter -> Contract.View method -> View renders`.

The View never reads from the Model. The Presenter hands it display-ready values (strings, booleans, `<F>ViewData`).

## A2. Folder structure

```
app/src/main/java/com/company/project/
├── App.kt                          (@HiltAndroidApp)
├── MainActivity.kt                 (@AndroidEntryPoint, NavHostFragment)
├── di/                             (NetworkModule, SecurityModule, RepositoryModule, PresenterModule ...)
├── core/
│   ├── config/AppConfig.kt
│   ├── network/                    (see B2)
│   ├── security/                   (see B3)
│   ├── database/
│   ├── logging/Logger.kt
│   ├── ui/                         (BaseFragment, shared custom views)
│   └── util/
├── domain/
│   ├── model/                      (User.kt, AuthToken.kt ...)
│   ├── repository/                 (interfaces)
│   └── usecase/                    (optional)
├── data/
│   ├── repository/                 (UserRepositoryImpl.kt)
│   └── mapper/
└── feature/
    ├── login/
    │   ├── LoginContract.kt        (View + Presenter interfaces)
    │   ├── LoginPresenter.kt
    │   ├── LoginFragment.kt
    │   └── LoginViewData.kt        (display-ready values)
    └── profile/ ... same shape
app/src/main/res/layout/            (fragment_login.xml, fragment_profile.xml ...)
app/src/main/res/navigation/nav_graph.xml
app/src/test/java/com/company/project/  (presenter tests, fakes/)
```

Rules:
- Group by FEATURE. Every screen is a module with the 4 files above + its layout XML.
- Interfaces live in `<F>Contract.kt` so Presenter tests can use a fake View.

## A3. Naming

- `<F>Contract` (with nested `View` and `Presenter`), `<F>Presenter`, `<F>Fragment`, `<F>ViewData`, layout `fragment_<f>.xml`.
- Fakes: `Fake<F>View`, `Fake<Repo>`.

## A4. Contract template

```kotlin
interface ProfileContract {
    interface View {
        fun showLoading()
        fun showProfile(data: ProfileViewData)
        fun showError(@StringRes messageRes: Int)
        fun showSaveSuccess()
        fun navigateToLogin()
    }

    interface Presenter {
        fun attach(view: View)
        fun detach()
        fun onViewReady()
        fun onSaveClicked(firstName: String)
        fun onLogoutClicked()
    }
}

data class ProfileViewData(val fullName: String, val email: String, val firstName: String, val avatarUrl: String?)
```

## A5. Presenter template

```kotlin
class ProfilePresenter @Inject constructor(
    private val userRepository: UserRepository,
    @MainDispatcher private val main: CoroutineDispatcher,
) : ProfileContract.Presenter {

    private var view: ProfileContract.View? = null
    private var scope: CoroutineScope? = null

    override fun attach(view: ProfileContract.View) {
        this.view = view
        scope = CoroutineScope(SupervisorJob() + main)
    }

    override fun detach() {
        scope?.cancel()
        scope = null
        view = null
    }

    override fun onViewReady() {
        view?.showLoading()
        scope?.launch {
            userRepository.fetchProfile()
                .onSuccess { view?.showProfile(it.toViewData()) }
                .onFailure { view?.showError(ErrorMessageMapper.messageRes(it)) }
        }
    }

    override fun onSaveClicked(firstName: String) { /* validate -> repository.updateProfile -> view?.showSaveSuccess() */ }

    override fun onLogoutClicked() {
        scope?.launch { userRepository.logout(); view?.navigateToLogin() }
    }

    private fun User.toViewData() = ProfileViewData(fullName, email, firstName, avatarUrl)
}
```

Presenter rules:
- Plain Kotlin class, constructor-injected interfaces only. No `android.view`, `android.content.Context` or Fragment imports.
- Holds the View as a nullable reference set in `attach` and cleared in `detach`, so it never leaks the Fragment.
- Owns its own `CoroutineScope`, created in `attach`, cancelled in `detach`. Dispatcher is injected so tests can replace it.
- Formats data for display (`ProfileViewData`). The View gets nothing it has to interpret.
- Presenters never talk to each other. Shared state goes through a service/repository (e.g. `SessionManager`).
- Bind the Presenter in a Hilt `PresenterModule` installed in `FragmentComponent` (or `@FragmentScoped`).

## A6. View (Fragment) template

```kotlin
@AndroidEntryPoint
class ProfileFragment : Fragment(R.layout.fragment_profile), ProfileContract.View {

    @Inject lateinit var presenter: ProfileContract.Presenter   // Hilt field injection; the only allowed lateinit

    private var _binding: FragmentProfileBinding? = null
    private val binding get() = requireNotNull(_binding)

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        _binding = FragmentProfileBinding.bind(view)
        binding.saveButton.setOnClickListener { presenter.onSaveClicked(binding.firstNameInput.text.toString()) }
        binding.logoutButton.setOnClickListener { presenter.onLogoutClicked() }
        presenter.attach(this)
        presenter.onViewReady()
    }

    override fun onDestroyView() {
        presenter.detach()
        _binding = null
        super.onDestroyView()
    }

    override fun showLoading() { binding.progress.isVisible = true; binding.content.isVisible = false }
    override fun showProfile(data: ProfileViewData) { /* set texts, hide progress */ }
    override fun showError(messageRes: Int) { /* Snackbar with getString(messageRes) */ }
    override fun showSaveSuccess() { /* Snackbar */ }
    override fun navigateToLogin() { findNavController().navigate(R.id.action_profile_to_login) }
}
```

View rules:
- ViewBinding only. No `findViewById`, no Kotlin synthetics, no DataBinding expressions with logic.
- Set `_binding = null` in `onDestroyView`, and detach the Presenter there.
- Click listeners only forward events to the Presenter. No `if` that encodes business rules.
- Fragment files stay small (< ~200 lines). Custom views go to `core/ui/`.
- Navigation is executed in the View, only when the Presenter calls a `navigateTo...` method.

## A7. NEW FILE CHECKLIST (MVP)

| You are creating | Put it in | Name | Must follow |
|---|---|---|---|
| A new screen | `feature/<f>/` + `res/layout/` | `<F>Contract.kt`, `<F>Presenter.kt`, `<F>Fragment.kt`, `<F>ViewData.kt`, `fragment_<f>.xml` | A4, A5, A6 |
| A destination | `res/navigation/nav_graph.xml` | `<f>Fragment` id + actions | A6 |
| A reusable UI piece | `core/ui/` | `<Thing>View.kt` | no Presenter dependency |
| A shared data class | `domain/model/` | noun | B4 |
| A new API call | Retrofit interface in `core/network/`, method in Repository | `<Domain>Api` | B2, B7 |
| Cross-repository business rule | `domain/usecase/` | `<Verb><Noun>UseCase` | B7 |
| Anything with tokens/secrets | `core/security/` | `<Thing>Service` | B3 |

Then: add `Fake<F>View` + `Fake<Repo>` + `<F>PresenterTest`, bind in `PresenterModule`, build, run tests.

## A8. Presenter testing

- Pure JVM tests. Inject a fake repository and `StandardTestDispatcher`, attach a `Fake<F>View` that records calls, call the presenter method, advance the dispatcher, assert the recorded calls (`showLoading` then `showProfile` or `showError`).
- Test that `detach()` cancels work: no View calls after detach.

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
