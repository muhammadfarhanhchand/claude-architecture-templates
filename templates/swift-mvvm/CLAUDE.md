# CLAUDE.md — MVVM (Model-View-ViewModel), Swift / SwiftUI

> Every new file in this repo MUST follow this document. Part A = MVVM rules. Part B = shared core (network, security, models, user). Part C = how Claude works here.

# PART A: MVVM PRESENTATION RULES

## A1. Roles

| Layer | Owns | Must NOT |
|---|---|---|
| **Model** | Domain structs, enums, rules (Part B4) | import SwiftUI/UIKit, know about ViewModels |
| **View** | SwiftUI `View`. Renders ViewModel state, forwards user intents | contain business logic, call repositories, format complex data, hold async work |
| **ViewModel** | Screen state + screen logic. Calls Repository protocols. Exposes `@Published` state and intent methods | import SwiftUI view types, reference a View, call `URLSession`/Keychain, call another ViewModel |

Data flow: `View intent -> ViewModel -> Repository -> ViewModel updates state -> View re-renders`.

## A2. Folder structure

```
ProjectName/
├── App/
│   ├── ProjectNameApp.swift
│   ├── DI/AppContainer.swift
│   └── Navigation/AppRouter.swift
├── Core/
│   ├── Config/AppConfig.swift
│   ├── Network/            (see B2)
│   ├── Security/           (see B3)
│   ├── Storage/
│   ├── Logging/Logger.swift
│   ├── DesignSystem/ (Colors, Typography, Components/)
│   └── Utilities/
├── Models/                 (User.swift, AuthToken.swift ...)
├── Repositories/           (UserRepository.swift ...)
├── Features/
│   ├── Login/
│   │   ├── LoginView.swift
│   │   ├── LoginViewModel.swift
│   │   └── LoginState.swift          (optional)
│   └── Profile/
│       ├── ProfileView.swift
│       ├── ProfileViewModel.swift
│       └── Components/ProfileHeaderView.swift
├── Resources/
└── Tests/
    ├── Mocks/
    ├── Core/
    └── Features/
```

Rules:
- Group by FEATURE. Each feature = `<F>View` + `<F>ViewModel` (+ small subviews in `Components/`).
- Shared UI goes to `Core/DesignSystem/Components/`.

## A3. Naming

- `<Feature>View`, `<Feature>ViewModel`, `<Feature>State`, `<Feature>Row`.
- One ViewModel per screen. Subviews receive plain values + closures, not the whole ViewModel, unless they are the screen root.

## A4. State modelling

Use ONE source of truth per screen:

```swift
enum ViewState<Content: Equatable>: Equatable {
    case idle
    case loading
    case content(Content)
    case empty
    case failed(message: String)
}
```

No scattered booleans (`isLoading`, `hasError`, `isEmpty`) that can contradict each other.

## A5. ViewModel template

```swift
@MainActor
final class ProfileViewModel: ObservableObject {
    // MARK: Output (read by the View)
    @Published private(set) var state: ViewState<User> = .idle
    @Published var editedFirstName = ""

    // MARK: Dependencies (injected via protocol)
    private let userRepository: UserRepositoryProtocol
    private let session: SessionManaging

    init(userRepository: UserRepositoryProtocol, session: SessionManaging) {
        self.userRepository = userRepository
        self.session = session
    }

    // MARK: Intents (called by the View)
    func onAppear() async {
        state = .loading
        do {
            let user = try await userRepository.fetchProfile()
            editedFirstName = user.firstName
            state = .content(user)
        } catch {
            state = .failed(message: ErrorMessageMapper.message(for: error))
        }
    }

    func saveTapped() async { /* validate -> repository.updateProfile -> update state */ }
    func logoutTapped() async { await userRepository.logout() }
}
```

ViewModel rules:
- `@MainActor`, `final class`, `ObservableObject` (or `@Observable` if the project targets iOS 17+; pick one project-wide and do not mix).
- State setters are `private(set)`. The View changes state only by calling intent methods.
- Dependencies are protocols passed to `init`.
- No `import SwiftUI` beyond what `ObservableObject`/`Combine` needs; never reference `Color`, `Image`, `View`.
- Cancel long tasks on disappear (`.task {}` handles it) and use `[weak self]` in Combine sinks.
- ViewModels never talk to each other. Shared state goes through a service (e.g. `SessionManaging`).

## A6. View template

```swift
struct ProfileView: View {
    @StateObject private var viewModel: ProfileViewModel
    init(viewModel: @autoclosure @escaping () -> ProfileViewModel) {
        _viewModel = StateObject(wrappedValue: viewModel())
    }

    var body: some View {
        content
            .navigationTitle("Profile")
            .task { await viewModel.onAppear() }
    }

    @ViewBuilder private var content: some View {
        switch viewModel.state {
        case .idle, .loading: ProgressView()
        case .failed(let msg): ErrorView(message: msg, retry: { Task { await viewModel.onAppear() } })
        case .empty: EmptyStateView()
        case .content(let user): ProfileForm(user: user, firstName: $viewModel.editedFirstName,
                                             onSave: { Task { await viewModel.saveTapped() } })
        }
    }
}
```

View rules:
- Views are declarative and small (< ~150 lines); extract subviews.
- `@StateObject` where the View creates/owns the ViewModel, `@ObservedObject` when it is passed in.
- No `if` logic that encodes business rules. Put it in the ViewModel as a computed property.
- Navigation decisions come from the ViewModel (state/events) and are executed by the router.

## A7. NEW FILE CHECKLIST (MVVM)

| You are creating | Put it in | Name | Must follow |
|---|---|---|---|
| A new screen | `Features/<F>/` | `<F>View.swift` + `<F>ViewModel.swift` | A5, A6 |
| Screen state type | `Features/<F>/` | `<F>State.swift` | A4 |
| A reusable UI piece | `Core/DesignSystem/Components/` | `<Thing>View` | no ViewModel dependency |
| A shared data struct | `Models/` | noun | B4 |
| A new API call | endpoint in `Core/Network/`, method in Repository | `<Domain>Endpoint` | B2, B7 |
| Anything with tokens/secrets | `Core/Security/` | `<Thing>Service` | B3 |

Then: add `Mock<Repo>` + `<F>ViewModelTests`, register in `AppContainer`, build, run tests.

## A8. ViewModel testing

- Inject a mock repository, call the intent, assert the resulting `state` sequence (`.loading` then `.content` or `.failed`).
- One test per state transition and per validation rule.

---

# PART B: SHARED CORE (identical in every pattern)

These layers sit under the presentation layer. They never import UIKit/SwiftUI and never know which pattern the screens use.

## B1. Layer map and dependency direction

```
Presentation (pattern layer)  ->  Domain/Repository  ->  Network | Storage | Security
```

- Dependencies point DOWN only. A lower layer never imports or references a higher one.
- Presentation never calls `APIClient`, `URLSession`, Keychain, or CoreData directly. It only talks to a Repository or Service protocol.
- Every cross-layer dependency is a protocol, injected through the initializer.

## B2. Network layer (`Core/Network/`)

Files and what each owns:

| File | Responsibility |
|---|---|
| `HTTPMethod.swift` | enum: get, post, put, patch, delete |
| `Endpoint.swift` | protocol + concrete endpoints: path, method, headers, query, body, `requiresAuth` |
| `APIClient.swift` | `APIClientProtocol` + `URLSession` implementation. Builds request, attaches auth, decodes, maps errors |
| `NetworkError.swift` | single error enum for the whole app |
| `AuthInterceptor.swift` | adds `Authorization` header, refreshes token on 401 once, then retries |
| `NetworkMonitor.swift` | reachability (NWPathMonitor) behind a protocol |
| `DTOs/` | Codable response/request structs, suffix `DTO`. Never used by Views |

Rules:
- One `APIClientProtocol`: `func request<T: Decodable>(_ endpoint: Endpoint) async throws -> T`.
- Endpoints are declared as an enum per domain (`UserEndpoint`, `AuthEndpoint`). No URL strings outside `Endpoint` files.
- Base URL, timeouts, and API version come from `AppConfig` (see B8). Never hard-coded.
- Always `async/await`. No completion-handler pyramids in new code.
- Decode with a shared `JSONDecoder` (`.convertFromSnakeCase`, ISO8601 dates), configured in one place.
- DTO -> domain Model mapping happens in the Repository, never in Views/ViewModels/Presenters/Controllers.
- Never log request bodies, tokens, or personal data. Logs are redacted (see B6).

Skeleton:

```swift
enum HTTPMethod: String { case get = "GET", post = "POST", put = "PUT", patch = "PATCH", delete = "DELETE" }

protocol Endpoint {
    var path: String { get }
    var method: HTTPMethod { get }
    var queryItems: [URLQueryItem]? { get }
    var body: Encodable? { get }
    var requiresAuth: Bool { get }
}

enum NetworkError: LocalizedError, Equatable {
    case noConnection, timeout, unauthorized, forbidden, notFound
    case server(status: Int), decoding, invalidRequest, certificatePinning, unknown
    var errorDescription: String? { /* user-safe messages only */ nil }
}

protocol APIClientProtocol {
    func request<T: Decodable>(_ endpoint: Endpoint) async throws -> T
}

final class APIClient: APIClientProtocol {
    private let session: URLSession
    private let config: AppConfig
    private let tokenProvider: TokenProviding
    init(session: URLSession, config: AppConfig, tokenProvider: TokenProviding) { /* assign */ 
        self.session = session; self.config = config; self.tokenProvider = tokenProvider
    }
    func request<T: Decodable>(_ endpoint: Endpoint) async throws -> T {
        // 1 build URLRequest  2 attach token if endpoint.requiresAuth
        // 3 perform  4 map status codes -> NetworkError  5 decode T
        fatalError("implement")
    }
}
```

## B3. Security layer (`Core/Security/`)

| File | Responsibility |
|---|---|
| `KeychainService.swift` | `SecureStoring` protocol + Keychain implementation (save/read/delete Data/String) |
| `TokenStore.swift` | `TokenProviding` protocol: access token, refresh token, expiry. Backed by Keychain only |
| `CertificatePinner.swift` | `URLSessionDelegate` implementing SSL pinning (public key hash pinning) |
| `BiometricAuthService.swift` | Face ID / Touch ID via LocalAuthentication behind a protocol |
| `EncryptionService.swift` | CryptoKit AES-GCM for sensitive local data |
| `SessionManager.swift` | owns login state and the current `User`; clears everything on logout |
| `JailbreakDetector.swift` | (optional) basic integrity checks |

Rules:
- Tokens, passwords, API secrets, and PII go in Keychain. NEVER in `UserDefaults`, plist, logs, or source code.
- No secrets committed to the repo. Keys come from `.xcconfig` / build settings / secure backend. Use `AppConfig` to read them.
- Passwords are never stored, never logged, never kept in a model after the request is sent.
- ATS stays enabled. No `NSAllowsArbitraryLoads`. HTTPS only.
- Pinning failures map to `NetworkError.certificatePinning` and are never silently ignored.
- Logout = clear tokens + clear `SessionManager.currentUser` + clear user-scoped caches + reset navigation to the login flow.
- Sensitive screens hide content in the app switcher snapshot.
- Biometric auth is a convenience gate on top of Keychain-held credentials, not a replacement for server auth.

Skeleton:

```swift
protocol SecureStoring {
    func save(_ data: Data, for key: String) throws
    func read(_ key: String) throws -> Data?
    func delete(_ key: String) throws
}

protocol TokenProviding {
    var accessToken: String? { get }
    func store(accessToken: String, refreshToken: String, expiresAt: Date) throws
    func clear() throws
}

protocol SessionManaging: AnyObject {
    var currentUser: User? { get }
    var isLoggedIn: Bool { get }
    func startSession(user: User, tokens: AuthToken) throws
    func endSession()
}
```

## B4. Model layer (`Models/`)

- Domain models are plain `struct`s: `Codable`, `Equatable`, `Identifiable` where relevant. No UI imports, no networking, no persistence calls inside.
- Immutable by default (`let`). Mutate by creating a modified copy.
- Computed properties for derived values (`fullName`, `isExpired`). No side effects.
- DTOs (network shape) are separate from domain Models. A Repository maps DTO -> Model.
- Never use `Any`, `[String: Any]`, or force-unwrap (`!`) in models.
- Optional only when the data is truly optional in the domain.
- Enums for fixed sets (`UserRole`, `AccountStatus`) with a safe `unknown` fallback case for decoding.

## B5. User object (`Models/User.swift`, `Models/AuthToken.swift`)

The `User` model is the single representation of the logged-in person across the app.

```swift
struct User: Codable, Equatable, Identifiable {
    let id: String
    let email: String
    let firstName: String
    let lastName: String
    let phone: String?
    let avatarURL: URL?
    let role: UserRole
    let status: AccountStatus
    let createdAt: Date

    var fullName: String { "\(firstName) \(lastName)" }
}

enum UserRole: String, Codable { case admin, member, guest, unknown
    init(from decoder: Decoder) throws {
        self = UserRole(rawValue: try decoder.singleValueContainer().decode(String.self)) ?? .unknown
    }
}

enum AccountStatus: String, Codable { case active, suspended, pendingVerification, unknown }

struct AuthToken: Codable, Equatable {
    let accessToken: String
    let refreshToken: String
    let expiresAt: Date
    var isExpired: Bool { Date() >= expiresAt }
}
```

Rules:
- Exactly one `User` type. Never create `UserModel2`, `UserInfo`, `Profile` duplicates.
- The current user is owned by `SessionManager` only. Other types READ it through `SessionManaging`; they never keep their own copy as truth.
- `User` never contains the password or tokens. Tokens live in `AuthToken` + Keychain.
- A DTO such as `UserDTO` is mapped with `User(dto:)` in the Repository.
- Updating a user = Repository call -> new `User` value -> `SessionManager` updated -> screens refresh.

## B6. Error handling, logging, config

- One `NetworkError`, plus a small `AppError` for non-network failures (validation, storage, security). Repositories translate lower errors; the presentation layer only sees user-safe messages.
- Never show raw `error.localizedDescription` from the system to users; map to your own text.
- `Logger` wrapper over `os.Logger` with levels. Redact tokens, emails, and phone numbers. No `print()` in committed code.
- `AppConfig` (Core/Config/): base URL, API version, timeouts, feature flags, read from build config per environment (Debug / Staging / Release). No magic strings elsewhere.

## B7. Repositories (the only door to data)

```swift
protocol UserRepositoryProtocol {
    func login(email: String, password: String) async throws -> User
    func fetchProfile() async throws -> User
    func updateProfile(_ user: User) async throws -> User
    func logout() async
}

final class UserRepository: UserRepositoryProtocol {
    private let api: APIClientProtocol
    private let session: SessionManaging
    private let tokens: TokenProviding
    init(api: APIClientProtocol, session: SessionManaging, tokens: TokenProviding) {
        self.api = api; self.session = session; self.tokens = tokens
    }
    // call endpoint -> map DTO to User -> update session -> return User
}
```

- One Repository per domain (User, Orders, Payments). Named `<Domain>Repository` with a `<Domain>RepositoryProtocol`.
- Repository decides remote vs cache. Presentation never knows which.

## B8. Dependency injection (`App/DI/AppContainer.swift`)

- `AppContainer` builds the object graph once: `AppConfig` -> `SecureStoring` -> `TokenProviding` -> `SessionManaging` -> `APIClient` -> Repositories.
- Screens are created through factory methods on the container (`makeLoginScreen()`), which inject protocols.
- No singletons for stateful services. No service locators. No global mutable state.

## B9. Testing rules (all patterns)

- Test the logic layer of every feature (Controller logic / ViewModel / Presenter) with mocks of Repository protocols.
- Network: test `APIClient` with a `URLProtocol` stub. Never hit a real server in unit tests.
- Security: test Keychain wrapper with an in-memory fake `SecureStoring`.
- Name tests `test_<method>_<condition>_<expected>`.
- Mocks live in `Tests/Mocks/` and are named `Mock<Protocol>`.

## B10. Absolute prohibitions

- No force unwraps (`!`), no `try!`, no `as!` (except IBOutlets).
- No business logic in Views.
- No networking, Keychain, or database calls outside Core + Repositories.
- No secrets, tokens, or passwords in code, logs, UserDefaults, or analytics.
- No duplicate model types for the same concept.
- No file over ~300 lines. Split by responsibility.
- No new third-party dependency without stating why and asking first.

---

# PART C: HOW CLAUDE MUST WORK IN THIS REPO

1. Before writing any file, decide its layer using the tables above. If you cannot name the layer, stop and ask.
2. Create it in the exact folder the Structure section prescribes, with the exact naming rule.
3. Reuse existing types (`User`, `NetworkError`, `Endpoint`, Repositories). Search before creating anything new.
4. Show the full set of files you will create (path + one-line purpose) before generating a new feature, then create them.
5. After creating files: build, run tests, fix warnings, and report which layer rules you applied.
6. If a request would break a rule here (for example "call the API directly from the View"), do not do it. Explain the rule and implement the compliant version instead.
7. Never modify Core/Network or Core/Security behavior as a side effect of a feature task. Propose the change separately.
