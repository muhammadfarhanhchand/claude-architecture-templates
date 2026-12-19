# CLAUDE.md — MVP (Model-View-Presenter), Swift / UIKit

> Every new file in this repo MUST follow this document. Part A = MVP rules. Part B = shared core (network, security, models, user). Part C = how Claude works here.

# PART A: MVP PRESENTATION RULES

## A1. Roles

| Layer | Owns | Must NOT |
|---|---|---|
| **Model** | Domain structs, enums, rules (Part B4) | import UIKit, know about Presenters |
| **View** | `UIViewController` + `UIView`s that conform to a `<Feature>ViewProtocol`. PASSIVE: shows what it is told, forwards events | decide anything, call repositories, format data, hold business state |
| **Presenter** | All screen logic. Calls Repository protocols. Tells the View what to render through the View protocol | import UIKit, hold a strong reference to the View, know concrete View classes |

Data flow: `View event -> Presenter -> Repository -> Presenter -> ViewProtocol method -> View renders`.

The View never reads from the Model. The Presenter hands it display-ready values (strings, booleans, view-data structs).

## A2. Folder structure

```
ProjectName/
├── App/
│   ├── AppDelegate.swift
│   ├── SceneDelegate.swift
│   ├── DI/AppContainer.swift
│   └── Navigation/AppRouter.swift
├── Core/
│   ├── Config/AppConfig.swift
│   ├── Network/            (see B2)
│   ├── Security/           (see B3)
│   ├── Storage/
│   ├── Logging/Logger.swift
│   └── Utilities/
├── Models/                 (User.swift, AuthToken.swift ...)
├── Repositories/           (UserRepository.swift ...)
├── Features/
│   ├── Login/
│   │   ├── LoginViewProtocol.swift
│   │   ├── LoginPresenterProtocol.swift
│   │   ├── LoginPresenter.swift
│   │   ├── LoginViewController.swift
│   │   ├── LoginViewData.swift       (display-ready values)
│   │   └── LoginAssembly.swift       (builds & wires the module)
│   └── Profile/ ... same shape
├── Resources/
└── Tests/
    ├── Mocks/ (MockUserRepository, MockLoginView ...)
    ├── Core/
    └── Features/
```

Rules:
- Group by FEATURE. Every screen is a module with the 6 files above.
- Protocols are in their own files so Presenter tests can mock the View.

## A3. Naming

- `<F>ViewProtocol`, `<F>PresenterProtocol`, `<F>Presenter`, `<F>ViewController`, `<F>ViewData`, `<F>Assembly`.
- Mocks: `Mock<F>View`, `Mock<Repo>`.

## A4. Contracts

```swift
protocol LoginViewProtocol: AnyObject {
    func setLoading(_ isLoading: Bool)
    func showError(_ message: String)
    func setLoginButtonEnabled(_ isEnabled: Bool)
}

protocol LoginPresenterProtocol: AnyObject {
    func viewDidLoad()
    func emailChanged(_ text: String)
    func passwordChanged(_ text: String)
    func loginTapped()
}
```

## A5. Presenter template

```swift
final class LoginPresenter: LoginPresenterProtocol {
    // View is WEAK to avoid retain cycles
    private weak var view: LoginViewProtocol?
    private let userRepository: UserRepositoryProtocol
    private let validator: LoginValidating
    private let onLoginSuccess: (User) -> Void

    private var email = ""
    private var password = ""

    init(view: LoginViewProtocol,
         userRepository: UserRepositoryProtocol,
         validator: LoginValidating,
         onLoginSuccess: @escaping (User) -> Void) {
        self.view = view
        self.userRepository = userRepository
        self.validator = validator
        self.onLoginSuccess = onLoginSuccess
    }

    func viewDidLoad() { view?.setLoginButtonEnabled(false) }
    func emailChanged(_ text: String) { email = text; refreshButton() }
    func passwordChanged(_ text: String) { password = text; refreshButton() }

    func loginTapped() {
        view?.setLoading(true)
        Task { @MainActor [weak self] in
            guard let self else { return }
            defer { self.view?.setLoading(false) }
            do { self.onLoginSuccess(try await self.userRepository.login(email: self.email, password: self.password)) }
            catch { self.view?.showError(ErrorMessageMapper.message(for: error)) }
        }
    }

    private func refreshButton() {
        view?.setLoginButtonEnabled(validator.isValid(email: email, password: password))
    }
}
```

Presenter rules:
- `weak var view` always. No exceptions.
- Presenter has NO `import UIKit`. Pure Swift + Foundation.
- One Presenter per screen. Presenters never call each other; they use the Router/closures for navigation.
- UI-affecting calls to the View happen on the main actor.

## A6. View (ViewController) template

```swift
final class LoginViewController: UIViewController, LoginViewProtocol {
    var presenter: LoginPresenterProtocol!   // set by LoginAssembly

    override func viewDidLoad() { super.viewDidLoad(); presenter.viewDidLoad() }
    @objc private func loginTapped() { presenter.loginTapped() }

    // MARK: LoginViewProtocol
    func setLoading(_ isLoading: Bool) { /* spinner on/off */ }
    func showError(_ message: String) { /* label or alert */ }
    func setLoginButtonEnabled(_ isEnabled: Bool) { /* button */ }
}
```

View rules:
- The View holds the Presenter strongly; the Presenter holds the View weakly.
- No `if` on business data inside the View. It only renders what it receives.
- Text field edits are forwarded to the Presenter, which decides what to do.

## A7. Assembly (wiring)

```swift
enum LoginAssembly {
    static func make(container: AppContainer, onLoginSuccess: @escaping (User) -> Void) -> UIViewController {
        let vc = LoginViewController()
        let presenter = LoginPresenter(view: vc,
                                       userRepository: container.userRepository,
                                       validator: LoginValidator(),
                                       onLoginSuccess: onLoginSuccess)
        vc.presenter = presenter
        return vc
    }
}
```

All wiring happens in the Assembly. Nothing else constructs a Presenter.

## A8. NEW FILE CHECKLIST (MVP)

| You are creating | Put it in | Name | Must follow |
|---|---|---|---|
| A new screen | `Features/<F>/` (all 6 files) | per A3 | A4 to A7 |
| A shared data struct | `Models/` | noun | B4 |
| Display-ready data | `Features/<F>/` | `<F>ViewData` | plain struct, strings only |
| A new API call | endpoint in `Core/Network/`, method in Repository | `<Domain>Endpoint` | B2, B7 |
| Anything with tokens/secrets | `Core/Security/` | `<Thing>Service` | B3 |

Then: add `Mock<F>View` + `<F>PresenterTests`, build, run tests.

## A9. Presenter testing

- Create `MockLoginView` recording every call, inject `MockUserRepository`, call the Presenter method, assert the exact sequence (`setLoading(true)`, `showError`, `setLoading(false)`).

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
