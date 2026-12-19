# CLAUDE.md — MVC (Model-View-Controller), Swift / UIKit

> Every new file in this repo MUST follow this document. Part A = MVC rules. Part B = shared core (network, security, models, user). Part C = how Claude works here.

# PART A: MVC PRESENTATION RULES

## A1. Roles

| Layer | Owns | Must NOT |
|---|---|---|
| **Model** | Data structs, domain rules, enums | import UIKit, call the network, know about Views |
| **View** | `UIView` subclasses, cells, XIB/Storyboard/programmatic layout. Display + user input only | contain business logic, call repositories, hold models it decides on |
| **Controller** | `UIViewController`. Receives View events, calls Repository/Service, updates View | grow past ~300 lines, build URLRequests, touch Keychain, format complicated data inline |

Data flow: `View event -> Controller -> Repository -> Controller -> View update`.

Anti "Massive View Controller" rules:
- Extract formatting into `Formatters/` or `Presenters`-free helper structs.
- Extract table/collection logic into separate `DataSource` / `Delegate` objects.
- Extract validation into `Validators/`.
- Extract navigation into a `Coordinator` or a Router helper when a controller pushes more than 2 screens.
- If a controller needs more than 4 dependencies, split the screen.

## A2. Folder structure

```
ProjectName/
├── App/
│   ├── AppDelegate.swift
│   ├── SceneDelegate.swift
│   ├── DI/AppContainer.swift
│   └── Navigation/AppCoordinator.swift
├── Core/
│   ├── Config/AppConfig.swift
│   ├── Network/            (see B2)
│   ├── Security/           (see B3)
│   ├── Storage/
│   ├── Logging/Logger.swift
│   └── Utilities/ (Extensions/, Constants.swift)
├── Models/                 (shared domain models: User.swift, AuthToken.swift ...)
├── Repositories/           (UserRepository.swift, OrdersRepository.swift ...)
├── Features/
│   └── Login/
│       ├── Model/          LoginCredentials.swift, LoginValidator.swift
│       ├── View/           LoginView.swift, LoginButton.swift
│       └── Controller/     LoginViewController.swift
│   └── Profile/
│       ├── Model/          ProfileFormData.swift
│       ├── View/           ProfileView.swift, ProfileCell.swift
│       └── Controller/     ProfileViewController.swift, ProfileDataSource.swift
├── Resources/ (Assets, Localizable.strings, Info.plist)
└── Tests/
    ├── Mocks/
    ├── Core/
    └── Features/
```

Rules:
- Group by FEATURE first, then by Model / View / Controller inside it.
- Shared things used by 2+ features move to `Models/`, `Repositories/`, or `Core/`.

## A3. Naming

- `<Feature>ViewController`, `<Feature>View`, `<Feature>Cell`, `<Feature>DataSource`, `<Feature>Validator`.
- Repositories: `<Domain>Repository` + `<Domain>RepositoryProtocol`.
- Test files: `<Type>Tests`.

## A4. Controller template

```swift
final class LoginViewController: UIViewController {
    // MARK: Dependencies (injected)
    private let userRepository: UserRepositoryProtocol
    private let validator: LoginValidating
    private let onLoginSuccess: (User) -> Void

    // MARK: View
    private let loginView = LoginView()

    init(userRepository: UserRepositoryProtocol,
         validator: LoginValidating,
         onLoginSuccess: @escaping (User) -> Void) {
        self.userRepository = userRepository
        self.validator = validator
        self.onLoginSuccess = onLoginSuccess
        super.init(nibName: nil, bundle: nil)
    }
    required init?(coder: NSCoder) { fatalError("Use init(userRepository:...)") }

    override func loadView() { view = loginView }
    override func viewDidLoad() {
        super.viewDidLoad()
        loginView.onLoginTapped = { [weak self] email, password in self?.login(email, password) }
    }

    private func login(_ email: String, _ password: String) {
        guard validator.isValid(email: email, password: password) else {
            loginView.showError("Please enter a valid email and password."); return
        }
        loginView.setLoading(true)
        Task { @MainActor in
            defer { loginView.setLoading(false) }
            do { onLoginSuccess(try await userRepository.login(email: email, password: password)) }
            catch { loginView.showError(ErrorMessageMapper.message(for: error)) }
        }
    }
}
```

Controller rules:
- Dependencies come through `init`. No `UserRepository()` created inside a controller.
- UI updates on the main actor.
- `[weak self]` in every escaping closure.
- The View exposes closures or a delegate for events; the Controller never reaches into subviews.

## A5. View rules

- Views are dumb: expose `configure(with:)`, `showError(_:)`, `setLoading(_:)` and event closures.
- Views never import repositories, `User` persistence, or networking.
- Layout is programmatic or XIB, consistently across the project.

## A6. NEW FILE CHECKLIST (MVC)

When asked to create anything, decide which row applies:

| You are creating | Put it in | Name | Must follow |
|---|---|---|---|
| A new screen | `Features/<F>/Controller|View|Model` | `<F>ViewController` + `<F>View` | A4, A5 |
| A new data struct | `Models/` (shared) or `Features/<F>/Model/` | noun, no suffix | B4 |
| A new API call | endpoint in `Core/Network/`, method in a Repository | `<Domain>Endpoint` | B2, B7 |
| Anything touching tokens/secrets | `Core/Security/` | `<Thing>Service` | B3 |
| A table/collection data source | `Features/<F>/Controller/` | `<F>DataSource` | extract from controller |
| A validator/formatter | `Features/<F>/Model/` | `<F>Validator` | pure, testable |

Then: add tests, register in `AppContainer`, build, run tests.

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
