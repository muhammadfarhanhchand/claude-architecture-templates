# CLAUDE.md — MVVM (Model-View-ViewModel), Flutter / Dart / Riverpod

> Every new file in this repo MUST follow this document. Part A = MVVM rules. Part B = shared core (network, security, models, user). Part C = how Claude works here.
>
> Stack (checked December 2026): Flutter 3.50 stable (Dart 3.14), Riverpod 3 (`flutter_riverpod`), go_router, Dio, freezed + json_serializable, flutter_secure_storage, local_auth, mocktail. UI widgets from `package:material_ui` (the Material library that moved out of the Flutter SDK; `package:flutter/material.dart` is deprecated since Flutter 3.50).
>
> Minimums: `environment: sdk: ^3.14.0, flutter: ">=3.50.0"`. Upgrade these lines on purpose, never as a side effect.

# PART A: MVVM PRESENTATION RULES

## A1. Roles

| Layer | Owns | Must NOT |
|---|---|---|
| **Model** | Immutable domain classes, enums, rules (Part B4) | import Flutter (`package:flutter/*`, `material_ui`), Dio or storage |
| **View** | Widgets. Render `UiState`, forward user intents to the ViewModel | contain business logic, call repositories or Dio, read `SecureStorage`, hold mutable business state in `State<T>` |
| **ViewModel** | Screen state + screen logic. A Riverpod `Notifier` / `AsyncNotifier`. Calls Repository / UseCase interfaces through `ref` | import widgets, hold a `BuildContext`, navigate directly, call Dio/storage directly, call another ViewModel |

Data flow: `Widget intent -> ViewModel method -> Repository/UseCase -> ViewModel sets state -> Widget rebuilds (ref.watch)`.

Riverpod is the ViewModel layer AND the dependency-injection container (B8). Bloc/Cubit is an accepted MVVM variant, but pick one state library project-wide and do not mix.

## A2. Folder structure

One Dart package by default. Split into local packages (`packages/core`, `packages/feature_x`) only when the team grows; keep the same folder names.

```
lib/
├── main.dart                       (runApp(ProviderScope(child: App())))
├── app/
│   ├── app.dart                    (MaterialApp.router, theme, localization)
│   └── router/
│       ├── app_router.dart         (GoRouter provider, redirect on auth state)
│       └── routes.dart             (route names + paths)
├── core/
│   ├── config/app_config.dart
│   ├── network/                    (see B2)
│   ├── security/                   (see B3)
│   ├── storage/                    (local DB / cache, optional: drift or sqflite)
│   ├── logging/logger.dart
│   ├── design_system/              (theme/, widgets/)
│   └── util/
├── domain/
│   ├── model/                      (user.dart, auth_token.dart ...)
│   ├── repository/                 (user_repository.dart: abstract interface classes)
│   └── usecase/                    (optional: login_use_case.dart ...)
├── data/
│   ├── repository/                 (user_repository_impl.dart)
│   ├── dto/                        (user_dto.dart ...)
│   └── mapper/                     (user_mapper.dart)
└── features/
    ├── login/
    │   ├── login_screen.dart
    │   ├── login_view_model.dart
    │   └── login_ui_state.dart
    └── profile/
        ├── profile_screen.dart
        ├── profile_view_model.dart
        ├── profile_ui_state.dart
        └── widgets/profile_header.dart
test/                               (mirrors lib/; fakes/ for fake repositories)
integration_test/                   (critical flows only)
```

Rules:
- Group by FEATURE. Each feature = `<f>_screen.dart` + `<f>_view_model.dart` + `<f>_ui_state.dart` (+ small widgets in `widgets/`).
- File names `snake_case.dart`, one public class per file (plus its private helpers).
- Shared UI goes to `core/design_system/widgets/`.
- Generated files (`*.g.dart`, `*.freezed.dart`) are committed or ignored consistently project-wide; never edited by hand.

## A3. Naming

- `<Feature>Screen`, `<Feature>ViewModel`, `<Feature>UiState`, `<Feature>Event` (one-off events), `<feature>ViewModelProvider`.
- One ViewModel per screen. Child widgets receive plain values + callbacks (`ValueChanged<String>`, `VoidCallback`), never the ViewModel or `WidgetRef`.

## A4. State modelling

ONE source of truth per screen, as a sealed class:

```dart
sealed class ProfileUiState {
  const ProfileUiState();
}

final class ProfileLoading extends ProfileUiState {
  const ProfileLoading();
}

final class ProfileContent extends ProfileUiState {
  const ProfileContent({required this.user, required this.editedFirstName, this.isSaving = false});
  final User user;
  final String editedFirstName;
  final bool isSaving;

  ProfileContent copyWith({String? editedFirstName, bool? isSaving}) => ProfileContent(
        user: user,
        editedFirstName: editedFirstName ?? this.editedFirstName,
        isSaving: isSaving ?? this.isSaving,
      );
}

final class ProfileError extends ProfileUiState {
  const ProfileError(this.message);
  final UserMessage message;            // localisation key, never a raw exception text
}
```

- No scattered booleans (`isLoading`, `hasError`, `isEmpty`) that can contradict each other.
- Use `switch` expressions over the sealed type in the View so the compiler checks every state.
- For a pure "load and show" screen, `AsyncNotifier<T>` with `AsyncValue<T>` is allowed instead of a custom sealed class.
- One-off events (navigate, show snackbar) are NOT state. Expose them through a separate `StreamController<ProfileEvent>.broadcast()` on the ViewModel, or an `<feature>EventProvider`; the View listens with `ref.listen`.

## A5. ViewModel template

```dart
final profileViewModelProvider =
    NotifierProvider.autoDispose<ProfileViewModel, ProfileUiState>(ProfileViewModel.new);

class ProfileViewModel extends Notifier<ProfileUiState> {
  UserRepository get _users => ref.read(userRepositoryProvider);
  final _events = StreamController<ProfileEvent>.broadcast();

  Stream<ProfileEvent> get events => _events.stream;

  @override
  ProfileUiState build() {
    ref.onDispose(_events.close);
    Future.microtask(load);
    return const ProfileLoading();
  }

  // Intents (called by the Screen)
  Future<void> load() async {
    state = const ProfileLoading();
    final result = await _users.fetchProfile();
    if (!ref.mounted) return;
    state = switch (result) {
      Ok(:final value) => ProfileContent(user: value, editedFirstName: value.firstName),
      Err(:final error) => ProfileError(UserMessage.from(error)),
    };
  }

  void onFirstNameChanged(String value) {
    final s = state;
    if (s is ProfileContent) state = s.copyWith(editedFirstName: value);
  }

  Future<void> onSavePressed() async { /* validate -> _users.updateProfile -> state / event */ }

  Future<void> onLogoutPressed() async {
    await _users.logout();
    _events.add(const ProfileNavigateToLogin());
  }
}

sealed class ProfileEvent { const ProfileEvent(); }
final class ProfileNavigateToLogin extends ProfileEvent { const ProfileNavigateToLogin(); }
```

ViewModel rules:
- Dependencies come only from `ref.read(<interface>Provider)` (or `ref.watch` inside `build()` when the ViewModel must rebuild on change). Never `new` a repository inside a ViewModel.
- `state` is only set inside the ViewModel. The Screen changes state only by calling intent methods.
- After every `await`, check `ref.mounted` before touching `state`.
- No `import 'package:flutter/...'` and no `material_ui` import in a ViewModel. No `BuildContext`. Text is a `UserMessage` / localisation key, translated in the View.
- Use `.autoDispose` for screen ViewModels. Use `family` (or a constructor argument with Riverpod 3 generic notifiers) for route arguments.
- ViewModels never read another ViewModel's provider. Shared state goes through a service/repository provider (e.g. `sessionManagerProvider`).
- Optional: generate providers with `riverpod_generator` (`@riverpod class ProfileViewModel extends _$ProfileViewModel`). Pick generated or hand-written providers project-wide; do not mix.

## A6. View (Widget) template

```dart
class ProfileScreen extends ConsumerWidget {
  const ProfileScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final state = ref.watch(profileViewModelProvider);
    final vm = ref.read(profileViewModelProvider.notifier);

    ref.listen(profileEventsProvider, (_, next) {
      if (next.value case ProfileNavigateToLogin()) context.go(Routes.login);
    });

    return Scaffold(
      appBar: AppBar(title: Text(context.l10n.profileTitle)),
      body: switch (state) {
        ProfileLoading() => const LoadingView(),
        ProfileError(:final message) => ErrorView(message: message.text(context), onRetry: vm.load),
        ProfileContent() => ProfileForm(
            state: state,
            onFirstNameChanged: vm.onFirstNameChanged,
            onSave: vm.onSavePressed,
            onLogout: vm.onLogoutPressed,
          ),
      },
    );
  }
}
```

(`profileEventsProvider` is a `StreamProvider.autoDispose` that returns `ref.watch(profileViewModelProvider.notifier).events`.)

View rules:
- Screens are `ConsumerWidget` (or `ConsumerStatefulWidget` only when they own controllers such as `TextEditingController`, `AnimationController`, `ScrollController`). Every other widget is a plain `StatelessWidget` that takes values + callbacks, so it can be tested and previewed without Riverpod.
- `ref.watch` in `build`, `ref.read` in callbacks, `ref.listen` for side effects. Never `ref.read` a state in `build`.
- `const` constructors everywhere possible. Widgets small (< ~150 lines); extract when larger.
- No `if` logic that encodes business rules. Put it in the ViewModel as state.
- Navigation runs in the View (`context.go`, `context.push`) in reaction to events, or in the router's `redirect` for auth. The ViewModel never holds a `GoRouter` or `BuildContext`.
- Import widgets from `package:material_ui/material_ui.dart` (and `package:cupertino_ui/cupertino_ui.dart` for iOS-style widgets). Do not add new imports of `package:flutter/material.dart`; run `dart fix --apply --code=migrate_design_widgets` when migrating old files.
- Colors, spacing and text styles come from `Theme.of(context)` / design-system tokens, never literals.
- All user-visible strings come from `AppLocalizations` (`context.l10n`). No hard-coded text.

## A7. NEW FILE CHECKLIST (MVVM)

| You are creating | Put it in | Name | Must follow |
|---|---|---|---|
| A new screen | `lib/features/<f>/` | `<f>_screen.dart` + `<f>_view_model.dart` + `<f>_ui_state.dart` | A4, A5, A6 |
| A route | `lib/app/router/` | entry in `routes.dart` + `app_router.dart` | A6 |
| A reusable UI piece | `lib/core/design_system/widgets/` | `<thing>.dart` | no Riverpod dependency |
| A shared domain class | `lib/domain/model/` | noun | B4 |
| A new API call | method in `<Domain>Api` (`core/network/`), method in Repository | `<domain>_api.dart` | B2, B7 |
| Cross-repository business rule | `lib/domain/usecase/` | `<verb>_<noun>_use_case.dart` | B7 |
| Anything with tokens/secrets | `lib/core/security/` | `<thing>_service.dart` | B3 |

Then: add `Fake<Repo>` in `test/fakes/` + `<f>_view_model_test.dart`, register the provider, run `dart run build_runner build -d` if models changed, then analyze and test.

## A8. ViewModel testing

- Build a `ProviderContainer.test(overrides: [userRepositoryProvider.overrideWithValue(FakeUserRepository())])`, read the notifier, call the intent, assert the `state` sequence (`ProfileLoading` then `ProfileContent` or `ProfileError`). Use `container.listen` to record transitions.
- One test per state transition and per validation rule. Assert one-off events from `events`.
- Widget tests pump the plain `StatelessWidget` parts with fixed state; only a few tests pump a full screen inside `ProviderScope(overrides: ...)`.

---

# PART B: SHARED CORE (Flutter)

These layers sit under the presentation layer. They never import widgets (`material_ui`, `cupertino_ui`, `package:flutter/widgets.dart`) and never know which pattern the screens use.

## B1. Layer map and dependency direction

```
Presentation (features/)  ->  Domain (model, repository interfaces, use cases)  ->  Data / Core (network, storage, security)
```

- Dependencies point DOWN only. `domain/` imports nothing from `data/`, `core/network` or `features/`.
- Presentation never calls Dio, `FlutterSecureStorage`, `SharedPreferences` or a database directly. It only talks to a Repository or Service interface.
- Every cross-layer dependency is an `abstract interface class`, provided through a Riverpod provider (B8).

## B2. Network layer (`lib/core/network/`)

| File | Responsibility |
|---|---|
| `dio_client.dart` | builds the single `Dio` (base URL, timeouts, interceptors) from `AppConfig` |
| `auth_interceptor.dart` | `QueuedInterceptor`: adds `Authorization: Bearer <token>`; on 401 refreshes ONCE, retries, else ends the session |
| `<domain>_api.dart` | one class per domain (`UserApi`, `AuthApi`). Typed methods, all paths live here |
| `network_error.dart` | one sealed class for every network failure in the app |
| `safe_api_call.dart` | `Future<Result<T>> safeApiCall<T>(Future<T> Function() call)` mapping `DioException` to `NetworkError` |
| `connectivity.dart` | connectivity (`connectivity_plus`) behind an interface, exposed as `Stream<bool>` |
| `../../data/dto/` | `@JsonSerializable` request/response classes, suffix `Dto`. Never used by widgets |

Rules:
- Dio for HTTP (or `package:http`; pick one project-wide and do not mix). Retrofit-style codegen (`retrofit` package) is optional.
- No URL strings outside the `<Domain>Api` classes. Base URL, timeouts and API version come from `AppConfig` (B6).
- Always `Future` / `Stream` with `async`/`await`. No `.then()` chains in new code.
- Heavy JSON parsing (> ~100 KB) runs in `Isolate.run`, not on the UI isolate.
- DTO -> domain Model mapping happens in the Repository / `data/mapper/` (`extension UserDtoMapper on UserDto { User toDomain() }`), never in ViewModels or widgets.
- `LogInterceptor` only in debug builds (`kDebugMode`), with request/response bodies off and the `Authorization` header redacted.

Skeleton:

```dart
sealed class NetworkError implements Exception {
  const NetworkError();
}
final class NoConnection extends NetworkError { const NoConnection(); }
final class Timeout extends NetworkError { const Timeout(); }
final class Unauthorized extends NetworkError { const Unauthorized(); }
final class Forbidden extends NetworkError { const Forbidden(); }
final class NotFound extends NetworkError { const NotFound(); }
final class ServerError extends NetworkError { const ServerError(this.statusCode); final int statusCode; }
final class BadResponse extends NetworkError { const BadResponse(); }       // JSON / schema mismatch
final class CertificatePinning extends NetworkError { const CertificatePinning(); }
final class UnknownNetworkError extends NetworkError { const UnknownNetworkError([this.cause]); final Object? cause; }

sealed class Result<T> { const Result(); }
final class Ok<T> extends Result<T> { const Ok(this.value); final T value; }
final class Err<T> extends Result<T> { const Err(this.error); final AppError error; }

class UserApi {
  UserApi(this._dio);
  final Dio _dio;

  Future<UserDto> me() async =>
      UserDto.fromJson((await _dio.get<Map<String, dynamic>>('/v1/me')).data!);

  Future<UserDto> updateMe(UpdateUserRequestDto body) async =>
      UserDto.fromJson((await _dio.patch<Map<String, dynamic>>('/v1/me', data: body.toJson())).data!);
}

Future<Result<T>> safeApiCall<T>(Future<T> Function() call) async {
  try {
    return Ok(await call());
  } on DioException catch (e) {
    return Err(NetworkFailure(_map(e)));
  } on FormatException {
    return const Err(NetworkFailure(BadResponse()));
  } on TypeError {
    return const Err(NetworkFailure(BadResponse()));
  }
}

NetworkError _map(DioException e) => switch (e.type) {
      DioExceptionType.connectionTimeout ||
      DioExceptionType.sendTimeout ||
      DioExceptionType.receiveTimeout => const Timeout(),
      DioExceptionType.connectionError => const NoConnection(),
      DioExceptionType.badCertificate => const CertificatePinning(),
      DioExceptionType.badResponse => switch (e.response?.statusCode) {
          401 => const Unauthorized(),
          403 => const Forbidden(),
          404 => const NotFound(),
          final int code => ServerError(code),
          null => const UnknownNetworkError(),
        },
      _ => UnknownNetworkError(e.error),
    };
```

(`.data!` is the one allowed `!`: a missing body is caught as `TypeError` and becomes `BadResponse`.)

## B3. Security layer (`lib/core/security/`)

| File | Responsibility |
|---|---|
| `secure_storage.dart` | `SecureStorage` interface + implementation on `flutter_secure_storage` (iOS Keychain, Android Keystore-backed) |
| `token_store.dart` | `TokenStore` interface: access token, refresh token, expiry. Backed by `SecureStorage` only |
| `certificate_pinning.dart` | pins from `AppConfig`, applied through Dio's `IOHttpClientAdapter` (`validateCertificate` / `badCertificateCallback`) |
| `biometric_authenticator.dart` | `local_auth` behind an interface |
| `session_manager.dart` | owns login state and the current `User` (a `Notifier<User?>` provider); clears everything on logout |
| `device_integrity.dart` | (optional) jailbreak/root and app-attest / Play Integrity checks |

Rules:
- Tokens, passwords, API secrets and personal data are stored only through `SecureStorage`. NEVER in `SharedPreferences`, plain files, an unencrypted database, logs, or source code.
- No secrets committed to the repo. Build-time values come from `--dart-define-from-file=env/<flavor>.json` (file git-ignored, a `.example` copy committed) and are read only in `AppConfig`. Anything in the app binary can be extracted, so real API secrets stay on the backend.
- Passwords are never stored, never logged, never kept in state after the request is sent.
- HTTPS only. Android: no `usesCleartextTraffic`; iOS: no ATS exceptions.
- Pinning failures map to `CertificatePinning` and are never silently ignored.
- Logout = clear tokens + clear `SessionManager` user + clear user-scoped caches/DB + `ref.invalidate` user-scoped providers + router redirects to login.
- Sensitive screens hide content in the app switcher (`FLAG_SECURE` on Android via a platform channel or package; a privacy overlay on iOS).
- Release builds use `--obfuscate --split-debug-info=build/symbols`.
- Biometric auth is a convenience gate on top of stored credentials, not a replacement for server auth.

Skeleton:

```dart
abstract interface class SecureStorage {
  Future<void> write(String key, String value);
  Future<String?> read(String key);
  Future<void> delete(String key);
  Future<void> clear();
}

abstract interface class TokenStore {
  Future<String?> accessToken();
  Future<String?> refreshToken();
  Future<void> save(AuthToken token);
  Future<void> clear();
}

abstract interface class SessionManager {
  User? get currentUser;
  Stream<User?> get userChanges;
  bool get isLoggedIn;
  Future<void> startSession(User user, AuthToken token);
  Future<void> updateUser(User user);
  Future<void> endSession();
}
```

## B4. Model layer (`lib/domain/model/`)

- Domain models are immutable: `final` fields, `const` constructors, `copyWith`. Use `freezed` (`@freezed abstract class User with _$User`) or hand-written classes; pick one project-wide.
- No Flutter imports, no networking, no persistence calls inside.
- Getters for derived values (`fullName`, `isExpired`). No side effects.
- Three shapes, never mixed: `XxxDto` (network JSON, in `data/dto/`), `XxxRow` / `XxxEntity` (local DB), `Xxx` (domain). Mapping lives in `data/mapper/`.
- Never use `dynamic`, `Map<String, dynamic>` or `Object` in domain models. JSON maps stay inside DTOs.
- Nullable only when the data is truly optional in the domain.
- Enums for fixed sets (`UserRole`, `AccountStatus`) with an `unknown` fallback used when mapping unknown values.

## B5. User object (`lib/domain/model/user.dart`, `lib/domain/model/auth_token.dart`)

`User` is the single representation of the logged-in person across the app. Its fields match the backend and the Swift/Kotlin templates.

```dart
@immutable
final class User {
  const User({
    required this.id,
    required this.email,
    required this.firstName,
    required this.lastName,
    required this.role,
    required this.status,
    required this.createdAt,
    this.phone,
    this.avatarUrl,
  });

  final String id;
  final String email;
  final String firstName;
  final String lastName;
  final String? phone;
  final String? avatarUrl;
  final UserRole role;
  final AccountStatus status;
  final DateTime createdAt;

  String get fullName => '$firstName $lastName';

  User copyWith({String? firstName, String? lastName, String? phone, String? avatarUrl}) => User(
        id: id, email: email, role: role, status: status, createdAt: createdAt,
        firstName: firstName ?? this.firstName,
        lastName: lastName ?? this.lastName,
        phone: phone ?? this.phone,
        avatarUrl: avatarUrl ?? this.avatarUrl,
      );
}

enum UserRole {
  admin, member, guest, unknown;

  static UserRole from(String? raw) =>
      values.firstWhere((r) => r.name == raw?.toLowerCase(), orElse: () => UserRole.unknown);
}

enum AccountStatus { active, suspended, pendingVerification, unknown }

@immutable
final class AuthToken {
  const AuthToken({required this.accessToken, required this.refreshToken, required this.expiresAt});
  final String accessToken;
  final String refreshToken;
  final DateTime expiresAt;

  bool isExpired([DateTime? now]) => !(now ?? DateTime.now()).isBefore(expiresAt);

  @override
  String toString() => 'AuthToken(expiresAt: $expiresAt)';   // never print tokens
}
```

Rules:
- Exactly one `User` type. Never create `UserModel`, `UserInfo`, `Profile` duplicates.
- The current user is owned by `SessionManager` only. Others READ it through `sessionManagerProvider`; they never keep their own copy as truth.
- `User` never contains the password or tokens. Tokens live in `AuthToken` + `TokenStore`.
- `UserDto.toDomain()` lives in `data/mapper/user_mapper.dart`.
- Updating a user = Repository call -> new `User` -> `SessionManager.updateUser()` -> screens watching the session rebuild.

## B6. Error handling, logging, config

```dart
sealed class AppError { const AppError(); }
final class NetworkFailure extends AppError { const NetworkFailure(this.error); final NetworkError error; }
final class ValidationFailure extends AppError { const ValidationFailure(this.field); final String field; }
final class StorageFailure extends AppError { const StorageFailure(); }
final class SecurityFailure extends AppError { const SecurityFailure(); }
```

- One `NetworkError`, wrapped in a small `AppError` sealed class (`NetworkFailure`, `ValidationFailure`, `StorageFailure`, `SecurityFailure`). Repositories translate lower errors; presentation only sees user-safe text via `UserMessage.from(error)` -> localisation key.
- Never show `e.toString()` or a raw exception message to users.
- Repositories return `Future<Result<T>>`. They never throw to the UI.
- Uncaught errors go to `FlutterError.onError` and `PlatformDispatcher.instance.onError`, forwarded to the crash reporter in release.
- Logging through a `Logger` wrapper (no output in release unless sent to the crash reporter). Redact tokens, emails and phone numbers. No `print` / `debugPrint` in committed code (`avoid_print` lint on).
- `AppConfig` (`core/config/`): base URL, API version, timeouts, certificate pins, feature flags, read with `String.fromEnvironment` from `--dart-define-from-file` per flavor (dev / staging / prod). No magic strings elsewhere.

## B7. Repositories (the only door to data)

```dart
abstract interface class UserRepository {
  Future<Result<User>> login(String email, String password);
  Future<Result<User>> fetchProfile();
  Future<Result<User>> updateProfile(User user);
  Future<void> logout();
}

final class UserRepositoryImpl implements UserRepository {
  UserRepositoryImpl(this._api, this._authApi, this._session, this._tokens);
  final UserApi _api;
  final AuthApi _authApi;
  final SessionManager _session;
  final TokenStore _tokens;

  @override
  Future<Result<User>> fetchProfile() async {
    final result = await safeApiCall(() async => (await _api.me()).toDomain());
    if (result case Ok(:final value)) await _session.updateUser(value);
    return result;
  }
  // login / updateProfile / logout: call API -> map DTO -> update session -> return Result
}
```

- One Repository per domain (User, Orders, Payments). Interface `<Domain>Repository` in `domain/repository/`, implementation `<Domain>RepositoryImpl` in `data/repository/`.
- The Repository decides remote vs cache (local DB as single source of truth for offline-first features). Presentation never knows which.
- Business rules that span repositories go in a use case: `domain/usecase/<verb>_<noun>_use_case.dart` with one `call()` method.

## B8. Dependency injection (Riverpod providers)

- Riverpod is the only DI mechanism. No `get_it`, no service locators, no top-level mutable singletons.
- Each interface has one provider next to its implementation's wiring, e.g. `final userRepositoryProvider = Provider<UserRepository>((ref) => UserRepositoryImpl(ref.watch(userApiProvider), ...));`
- Graph: `appConfigProvider` -> `secureStorageProvider` -> `tokenStoreProvider` -> `sessionManagerProvider` -> `dioProvider` -> `<domain>ApiProvider` -> `<domain>RepositoryProvider` -> use cases -> ViewModels.
- Providers return the INTERFACE type, so tests override them with fakes.
- `ProviderScope` exists once, in `main.dart`. Async startup work (reading tokens, config) is done before `runApp` or in a `FutureProvider` the router waits for.

## B9. Testing rules

- Unit-test every ViewModel and UseCase with fakes of Repository interfaces (`flutter_test` / `package:test` + `ProviderContainer.test`). `mocktail` only where a fake is impractical.
- Network: test `<Domain>Api` and `safeApiCall` with a fake `HttpClientAdapter` (or `http_mock_adapter`). Never hit a real server in tests.
- Security: test `TokenStore` with an in-memory `FakeSecureStorage`.
- Widget tests for components and screen states; golden tests optional. `integration_test` for critical flows only (login, checkout).
- Test names describe behaviour: `test('fetchProfile emits Content when repository succeeds', ...)`, grouped by method with `group`.
- Fakes live in `test/fakes/` and are named `Fake<Interface>`.

## B10. Absolute prohibitions

- No `!` null assertions (except the documented `response.data!` in `<Domain>Api`), no `dynamic`, no unchecked `as` casts, no `late` fields that can be read before set.
- No business logic in widgets. No `setState` for business data.
- No Dio, storage, database or `local_auth` calls outside `core/` + `data/`.
- No secrets, tokens or passwords in code, logs, `SharedPreferences`, analytics or crash reports.
- No duplicate model types for the same concept.
- No new imports of `package:flutter/material.dart` or `package:flutter/cupertino.dart`; use `material_ui` / `cupertino_ui`.
- No file over ~300 lines. Split by responsibility.
- No new package without stating why and asking first. Versions live in `pubspec.yaml` with caret ranges and are upgraded with `flutter pub upgrade --major-versions` on purpose, never as a side effect.
- `analysis_options.yaml` includes `package:flutter_lints/flutter.yaml` (or `very_good_analysis`) plus `strict-casts`, `strict-inference`, `strict-raw-types`. Do not add `// ignore:` to silence a lint without a comment saying why.

---

# PART C: HOW CLAUDE MUST WORK IN THIS REPO

1. Before writing any file, decide its layer using the tables above. If you cannot name the layer, stop and ask.
2. Create it in the exact folder the Structure section prescribes, with the exact naming rule.
3. Reuse existing types (`User`, `NetworkError`, `Result`, `safeApiCall`, Repositories, design-system widgets). Search before creating anything new.
4. Show the full set of files you will create (path + one-line purpose) before generating a new feature, then create them.
5. After creating files: run `dart run build_runner build -d` (if codegen is used), `dart format .`, `flutter analyze` and `flutter test`; fix errors and warnings, and report which layer rules you applied.
6. If a request would break a rule here (for example "call Dio directly from the widget"), do not do it. Explain the rule and implement the compliant version instead.
7. Never modify `core/network` or `core/security` behavior as a side effect of a feature task. Propose the change separately.
8. When checking a Flutter or package API, use the version in `pubspec.lock`. Do not use APIs from a newer major version than the project has.
