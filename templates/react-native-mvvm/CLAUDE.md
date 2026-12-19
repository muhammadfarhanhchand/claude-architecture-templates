# CLAUDE.md — MVVM (hooks as ViewModels), React Native / Expo / TypeScript

> Every new file in this repo MUST follow this document. Part A = MVVM rules. Part B = shared core (network, security, models, user). Part C = how Claude works here.
>
> Stack (checked December 2026): Expo SDK 58 (React Native 0.88, React 19.3), New Architecture, Hermes, TypeScript in `strict` mode, Expo Router (file-based navigation), TanStack Query v5 (server state), Zustand v5 (client/session state), Zod v4 (runtime validation of API data), `expo-secure-store`, `expo-local-authentication`, Jest + `jest-expo` + React Native Testing Library, MSW for network mocks.
>
> Expo SDK 59 (React Native 0.89) is in beta and due in early January 2027. Upgrade with `npx expo install expo@latest --fix` on purpose, never as a side effect. Bare React Native (no Expo) works with the same rules: replace the `expo-*` modules with their community equivalents and keep the layers.

# PART A: MVVM PRESENTATION RULES

## A1. Roles

| Layer | Owns | Must NOT |
|---|---|---|
| **Model** | Immutable domain types, enums, pure rules (Part B4) | import React, React Native, Expo or the API client |
| **View** | Components (`.tsx`). Render the ViewModel's `state`, call its `actions` | contain business logic, call `fetch`/the API client/repositories, read SecureStore, use `useQuery` directly |
| **ViewModel** | A custom hook `use<Feature>ViewModel()`. Screen state + screen logic. Calls Repository / UseCase interfaces (via TanStack Query or directly) | render JSX, import components, call `fetch`/SecureStore directly, call another screen's ViewModel hook |

Data flow: `Component calls action -> ViewModel hook -> Repository/UseCase -> query cache / store updates -> hook returns new state -> Component re-renders`.

## A2. Folder structure

```
app/                                  (Expo Router: routes only, thin)
├── _layout.tsx                       (providers: QueryClientProvider, DependenciesProvider, auth gate)
├── (auth)/login.tsx                  (export default function LoginRoute() { return <LoginScreen /> })
└── (app)/
    ├── _layout.tsx                   (redirects to login when there is no session)
    └── profile.tsx
src/
├── core/
│   ├── config/appConfig.ts
│   ├── network/                      (see B2)
│   ├── security/                     (see B3)
│   ├── storage/                      (optional: expo-sqlite / MMKV for non-secret cache)
│   ├── logging/logger.ts
│   ├── di/                           (dependencies.ts, DependenciesProvider.tsx)
│   ├── designSystem/                 (theme/, components/)
│   └── util/
├── domain/
│   ├── model/                        (user.ts, authToken.ts ...)
│   ├── repository/                   (userRepository.ts: interfaces)
│   └── usecase/                      (optional: loginUseCase.ts ...)
├── data/
│   ├── repository/                   (userRepositoryImpl.ts)
│   ├── dto/                          (userDto.ts: Zod schemas + inferred types)
│   └── mapper/                       (userMapper.ts)
└── features/
    ├── login/
    │   ├── LoginScreen.tsx
    │   ├── useLoginViewModel.ts
    │   └── loginState.ts
    └── profile/
        ├── ProfileScreen.tsx
        ├── useProfileViewModel.ts
        ├── profileState.ts
        └── components/ProfileHeader.tsx
__tests__/ or colocated *.test.ts(x)  (pick one project-wide; fakes in src/test/fakes/)
```

Rules:
- Files in `app/` are routes only: read route params, render one `<Feature>Screen`. No logic, no data fetching.
- Group by FEATURE in `src/features/`. Each feature = `<Feature>Screen.tsx` + `use<Feature>ViewModel.ts` + `<feature>State.ts` (+ small components in `components/`).
- Imports use the `@/` alias for `src/` (set in `tsconfig.json` `paths`). No `../../../` chains.
- Shared UI goes to `src/core/designSystem/components/`.

## A3. Naming

- Components `PascalCase.tsx`; hooks and other modules `camelCase.ts`.
- `<Feature>Screen`, `use<Feature>ViewModel`, `<Feature>State`, `<Feature>Actions`, `<Feature>Event`.
- One ViewModel hook per screen. Child components receive plain props + callbacks, never the ViewModel object.
- Named exports everywhere, except the default export Expo Router requires in `app/` route files.

## A4. State modelling

ONE source of truth per screen, as a discriminated union:

```ts
export type ProfileState =
  | { readonly status: 'loading' }
  | { readonly status: 'error'; readonly message: UserMessage }
  | {
      readonly status: 'content';
      readonly user: User;
      readonly editedFirstName: string;
      readonly isSaving: boolean;
    };
```

- No scattered booleans (`isLoading`, `hasError`, `isEmpty`) that can contradict each other.
- Render with a `switch (state.status)` that ends in an `assertNever(state)` default, so TypeScript checks every case.
- Server data lives in the TanStack Query cache; the ViewModel derives `state` from the query result plus local form state. Do not copy query data into `useState`.
- One-off events (navigate, toast) are NOT state. The ViewModel exposes them as callbacks it receives (`onLoggedOut`) or calls `router` inside an action; never as a boolean flag in state.

## A5. ViewModel template

```ts
export interface ProfileActions {
  retry(): void;
  changeFirstName(value: string): void;
  save(): void;
  logout(): void;
}

export function useProfileViewModel(): { state: ProfileState; actions: ProfileActions } {
  const { userRepository } = useDependencies();
  const router = useRouter();
  const queryClient = useQueryClient();
  const [editedFirstName, setEditedFirstName] = useState<string | null>(null);

  const profile = useQuery({
    queryKey: queryKeys.profile,
    queryFn: () => unwrap(userRepository.fetchProfile()),
  });

  const saveMutation = useMutation({
    mutationFn: (user: User) => unwrap(userRepository.updateProfile(user)),
    onSuccess: (user) => queryClient.setQueryData(queryKeys.profile, user),
  });

  const state: ProfileState = (() => {
    if (profile.isPending) return { status: 'loading' };
    if (profile.isError) return { status: 'error', message: toUserMessage(profile.error) };
    return {
      status: 'content',
      user: profile.data,
      editedFirstName: editedFirstName ?? profile.data.firstName,
      isSaving: saveMutation.isPending,
    };
  })();

  const actions: ProfileActions = {
    retry: () => void profile.refetch(),
    changeFirstName: setEditedFirstName,
    save: () => {
      if (state.status !== 'content') return;
      const firstName = state.editedFirstName.trim();
      if (firstName.length === 0) return;               // real apps: set a validation message in state
      saveMutation.mutate({ ...state.user, firstName });
    },
    logout: () => {
      void userRepository.logout().then(() => router.replace('/login'));
    },
  };

  return { state, actions };
}
```

(`unwrap` turns a `Result<T>` into a resolved value or a thrown `AppError`, because TanStack Query reports failure through rejection. It lives in `src/core/network/result.ts`.)

ViewModel rules:
- Dependencies come only from `useDependencies()` (B8). Never import a concrete repository or the API client into a ViewModel.
- Query keys come from one `queryKeys` object in `src/core/network/queryKeys.ts`. No inline string arrays.
- The hook returns `{ state, actions }`. Components never receive raw `useQuery` results.
- No JSX and no component imports in a ViewModel file (`.ts`, not `.tsx`).
- Text shown to the user is a `UserMessage` (localisation key), translated in the View.
- ViewModels never call another screen's ViewModel hook. Shared state goes through a store or repository (e.g. `useSessionStore`).
- Wrap actions in `useCallback` only when a child is memoised and profiling shows it matters. With React Compiler enabled, do not add manual `useMemo`/`useCallback`.

## A6. View (Component) template

```tsx
export function ProfileScreen() {
  const { state, actions } = useProfileViewModel();
  const { t } = useTranslation();

  switch (state.status) {
    case 'loading':
      return <LoadingView />;
    case 'error':
      return <ErrorView message={t(state.message)} onRetry={actions.retry} />;
    case 'content':
      return (
        <ProfileForm
          user={state.user}
          firstName={state.editedFirstName}
          isSaving={state.isSaving}
          onFirstNameChange={actions.changeFirstName}
          onSave={actions.save}
          onLogout={actions.logout}
        />
      );
    default:
      return assertNever(state);
  }
}
```

View rules:
- Function components only. Every component except `<Feature>Screen` is presentational: props in, callbacks out, no hooks that fetch or touch storage.
- Props are typed with an explicit `interface <Component>Props`. No `any`, no `React.FC`.
- Styles via `StyleSheet.create` (or the project's chosen styling library; pick one) using design-system tokens. No inline magic numbers or colors.
- Lists use `FlatList` / `FlashList` with a stable `keyExtractor`, never `.map()` inside a `ScrollView` for long data.
- All user-visible strings go through the i18n function. No hard-coded text.
- Accessibility: every touchable has `accessibilityRole` and an `accessibilityLabel` when it has no text.
- Navigation runs through Expo Router (`router.push`, `<Link>`, `<Redirect>`). Auth gating lives in `app/(app)/_layout.tsx`, not in each screen.
- Components small (< ~150 lines); extract when larger.

## A7. NEW FILE CHECKLIST (MVVM)

| You are creating | Put it in | Name | Must follow |
|---|---|---|---|
| A new screen | `src/features/<feature>/` | `<Feature>Screen.tsx` + `use<Feature>ViewModel.ts` + `<feature>State.ts` | A4, A5, A6 |
| A route | `app/(group)/` | `<route>.tsx` rendering the Screen | A2 |
| A reusable UI piece | `src/core/designSystem/components/` | `<Thing>.tsx` | no ViewModel dependency |
| A shared domain type | `src/domain/model/` | noun | B4 |
| A new API call | method in `<domain>Api.ts` (`core/network/`), Zod schema in `data/dto/`, method in Repository | `<domain>Api` | B2, B7 |
| Cross-repository business rule | `src/domain/usecase/` | `<verb><Noun>UseCase.ts` | B7 |
| Anything with tokens/secrets | `src/core/security/` | `<thing>Service.ts` | B3 |

Then: add `Fake<Repo>` in `src/test/fakes/` + `use<Feature>ViewModel.test.ts`, register the dependency in `dependencies.ts`, then type-check, lint and test.

## A8. ViewModel testing

- Use `renderHook` from React Native Testing Library with a wrapper that provides a fresh `QueryClient` (retries off) and `DependenciesProvider` with fakes. Call actions inside `act`, assert `result.current.state` with `waitFor` (`loading` then `content` or `error`).
- One test per state transition and per validation rule. Mock `expo-router` with a spy to assert navigation.

---

# PART B: SHARED CORE (React Native)

These layers sit under the presentation layer. They never import React Native components and never know which pattern the screens use. Everything below `src/core/network`, `src/domain` and `src/data` is plain TypeScript.

## B1. Layer map and dependency direction

```
Presentation (app/, src/features/)  ->  Domain (model, repository interfaces, use cases)  ->  Data / Core (network, storage, security)
```

- Dependencies point DOWN only. `src/domain/` imports nothing from `src/data/`, `src/core/network` or `src/features/`. Enforce with ESLint `import/no-restricted-paths` (or `eslint-plugin-boundaries`).
- Presentation never calls `fetch`, the API client, `expo-secure-store`, `AsyncStorage` or a database directly. It only talks to a Repository or Service interface.
- Every cross-layer dependency is a TypeScript `interface`, provided through the dependency container (B8).

## B2. Network layer (`src/core/network/`)

| File | Responsibility |
|---|---|
| `httpClient.ts` | one `HttpClient` built on `fetch`: base URL, timeout (`AbortSignal.timeout`), JSON, auth header, 401 refresh-once |
| `<domain>Api.ts` | one module per domain (`userApi`, `authApi`). Typed functions, all paths live here, responses parsed with Zod |
| `networkError.ts` | one discriminated union for every network failure in the app |
| `result.ts` | `Result<T>`, `ok`, `err`, `unwrap` |
| `safeApiCall.ts` | `safeApiCall<T>(fn): Promise<Result<T>>` mapping thrown errors to `NetworkError` |
| `queryKeys.ts` | every TanStack Query key in one object |
| `connectivity.ts` | `@react-native-community/netinfo` behind an interface; wire to TanStack Query's `onlineManager` |

Rules:
- `fetch` through `httpClient` (or axios; pick one project-wide and do not mix).
- No URL strings outside the `<domain>Api` modules. Base URL, timeouts and API version come from `appConfig` (B6).
- Always `async`/`await`. No `.then()` chains in new code except fire-and-forget in actions.
- Every response is validated with its Zod schema (`UserDtoSchema.parse(json)`). Never cast JSON with `as`.
- DTO -> domain Model mapping happens in `src/data/mapper/`, never in ViewModels or components.
- Logging of requests only in `__DEV__`, never bodies, with the `Authorization` header redacted.

Skeleton:

```ts
export type NetworkError =
  | { readonly kind: 'noConnection' }
  | { readonly kind: 'timeout' }
  | { readonly kind: 'unauthorized' }
  | { readonly kind: 'forbidden' }
  | { readonly kind: 'notFound' }
  | { readonly kind: 'server'; readonly status: number }
  | { readonly kind: 'badResponse' }                 // Zod / JSON mismatch
  | { readonly kind: 'unknown'; readonly cause?: unknown };

export type AppError =
  | { readonly type: 'network'; readonly error: NetworkError }
  | { readonly type: 'validation'; readonly field: string }
  | { readonly type: 'storage' }
  | { readonly type: 'security' };

export type Result<T> = { readonly ok: true; readonly value: T } | { readonly ok: false; readonly error: AppError };
export const ok = <T>(value: T): Result<T> => ({ ok: true, value });
export const err = <T = never>(error: AppError): Result<T> => ({ ok: false, error });

export async function unwrap<T>(result: Promise<Result<T>>): Promise<T> {
  const r = await result;
  if (r.ok) return r.value;
  throw r.error;
}

export class HttpError extends Error {
  constructor(readonly status: number) {
    super(`HTTP ${status}`);
  }
}

export async function safeApiCall<T>(call: () => Promise<T>): Promise<Result<T>> {
  try {
    return ok(await call());
  } catch (e: unknown) {
    return err({ type: 'network', error: toNetworkError(e) });
  }
}

function toNetworkError(e: unknown): NetworkError {
  if (e instanceof HttpError) {
    switch (e.status) {
      case 401: return { kind: 'unauthorized' };
      case 403: return { kind: 'forbidden' };
      case 404: return { kind: 'notFound' };
      default: return { kind: 'server', status: e.status };
    }
  }
  if (e instanceof z.ZodError || e instanceof SyntaxError) return { kind: 'badResponse' };
  if (e instanceof DOMException && e.name === 'TimeoutError') return { kind: 'timeout' };
  if (e instanceof TypeError) return { kind: 'noConnection' };   // fetch network failure
  return { kind: 'unknown', cause: e };
}

export function createUserApi(http: HttpClient) {
  return {
    me: async (): Promise<UserDto> => UserDtoSchema.parse(await http.get('/v1/me')),
    updateMe: async (body: UpdateUserRequestDto): Promise<UserDto> =>
      UserDtoSchema.parse(await http.patch('/v1/me', body)),
  };
}
export type UserApi = ReturnType<typeof createUserApi>;
```

## B3. Security layer (`src/core/security/`)

| File | Responsibility |
|---|---|
| `secureStorage.ts` | `SecureStorage` interface + implementation on `expo-secure-store` (iOS Keychain, Android Keystore) |
| `tokenStore.ts` | `TokenStore` interface: access token, refresh token, expiry. Backed by `SecureStorage` only |
| `certificatePinning.ts` | pins from `appConfig`, applied with a native pinning module (Expo config plugin) in release builds |
| `biometricAuthenticator.ts` | `expo-local-authentication` behind an interface |
| `sessionStore.ts` | Zustand store that owns login state and the current `User`; clears everything on logout |
| `deviceIntegrity.ts` | (optional) jailbreak/root checks, App Attest / Play Integrity |

Rules:
- Tokens, passwords, API secrets and personal data are stored only through `SecureStorage`. NEVER in `AsyncStorage`, MMKV without encryption, a Zustand `persist` store, logs, or source code.
- No secrets in the repo. Public build-time values use `EXPO_PUBLIC_*` variables from git-ignored `.env.<env>` files (a `.env.example` is committed) or `app.config.ts` `extra`, and are read only in `appConfig`. Everything in the JS bundle is public, so real API secrets stay on the backend.
- Passwords are never stored, never logged, never kept in state after the request is sent.
- HTTPS only. No ATS exceptions on iOS, no `usesCleartextTraffic` on Android in release.
- Pinning failures are reported as a security error and never silently ignored.
- Logout = clear tokens + reset `sessionStore` + `queryClient.clear()` + clear user-scoped storage + `router.replace('/login')`.
- Sensitive screens hide content in the app switcher (`expo-screen-capture` / a privacy overlay).
- Biometric auth is a convenience gate on top of stored credentials, not a replacement for server auth.

Skeleton:

```ts
export interface SecureStorage {
  set(key: string, value: string): Promise<void>;
  get(key: string): Promise<string | null>;
  remove(key: string): Promise<void>;
}

export interface TokenStore {
  accessToken(): Promise<string | null>;
  refreshToken(): Promise<string | null>;
  save(token: AuthToken): Promise<void>;
  clear(): Promise<void>;
}

export interface SessionState {
  readonly currentUser: User | null;
  readonly isLoggedIn: boolean;
  startSession(user: User, token: AuthToken): Promise<void>;
  updateUser(user: User): void;
  endSession(): Promise<void>;
}
```

## B4. Model layer (`src/domain/model/`)

- Domain models are `type`s with `readonly` fields. Change a value by creating a new object (`{ ...user, firstName }`). Never mutate.
- No React, React Native or Expo imports, no networking, no persistence inside.
- Derived values are pure functions next to the type (`fullName(user)`, `isExpired(token)`).
- Three shapes, never mixed: `XxxDto` (network, inferred from the Zod schema in `data/dto/`), `XxxRow` (local DB), `Xxx` (domain). Mapping lives in `data/mapper/`.
- Never use `any`, `object`, `Record<string, unknown>` or `as` casts in models. `unknown` only at the network boundary, before Zod parses it.
- Optional (`?` / `| null`) only when the data is truly optional in the domain.
- Fixed sets are string-literal unions (`UserRole`) with an `'unknown'` fallback used when mapping unknown values. No TypeScript `enum`.

## B5. User object (`src/domain/model/user.ts`, `src/domain/model/authToken.ts`)

`User` is the single representation of the logged-in person across the app. Its fields match the backend and the Swift/Kotlin/Flutter templates.

```ts
export type UserRole = 'admin' | 'member' | 'guest' | 'unknown';
export type AccountStatus = 'active' | 'suspended' | 'pendingVerification' | 'unknown';

export type User = {
  readonly id: string;
  readonly email: string;
  readonly firstName: string;
  readonly lastName: string;
  readonly phone: string | null;
  readonly avatarUrl: string | null;
  readonly role: UserRole;
  readonly status: AccountStatus;
  readonly createdAt: Date;
};

export const fullName = (u: User): string => `${u.firstName} ${u.lastName}`;

const ROLES: readonly UserRole[] = ['admin', 'member', 'guest'];
export const toUserRole = (raw: string | null | undefined): UserRole =>
  ROLES.find((r) => r === raw?.toLowerCase()) ?? 'unknown';

export type AuthToken = {
  readonly accessToken: string;
  readonly refreshToken: string;
  readonly expiresAt: Date;
};

export const isExpired = (t: AuthToken, now: Date = new Date()): boolean =>
  now.getTime() >= t.expiresAt.getTime();
// Never log or serialise an AuthToken. Log only `expiresAt`.
```

Rules:
- Exactly one `User` type. Never create `UserModel`, `UserInfo`, `Profile` duplicates.
- The current user is owned by `sessionStore` only. Others READ it with `useSessionStore((s) => s.currentUser)`; they never keep their own copy as truth.
- `User` never contains the password or tokens. Tokens live in `AuthToken` + `TokenStore`.
- `toUser(dto: UserDto): User` lives in `data/mapper/userMapper.ts`.
- Updating a user = Repository call -> new `User` -> `sessionStore.updateUser()` + query cache update -> screens re-render.

## B6. Error handling, logging, config

- One `NetworkError` union inside one `AppError` union (`network`, `validation`, `storage`, `security`). Repositories translate lower errors; presentation only sees user-safe text via `toUserMessage(error)` -> localisation key.
- Never show `error.message` or a stack to users.
- Repositories return `Promise<Result<T>>`. They never throw to the UI; `unwrap` is used only at the TanStack Query boundary.
- A root error boundary (Expo Router `ErrorBoundary` export) catches render errors and reports them in release.
- Logging through a `logger` wrapper (silent in release unless sent to the crash reporter). Redact tokens, emails and phone numbers. No `console.log` in committed code (`no-console` lint rule).
- `appConfig` (`src/core/config/`): base URL, API version, timeouts, certificate pins, feature flags, read from `process.env.EXPO_PUBLIC_*` / `expo-constants` and validated with Zod at startup. No magic strings elsewhere.

## B7. Repositories (the only door to data)

```ts
export interface UserRepository {
  login(email: string, password: string): Promise<Result<User>>;
  fetchProfile(): Promise<Result<User>>;
  updateProfile(user: User): Promise<Result<User>>;
  logout(): Promise<void>;
}

export function createUserRepository(deps: {
  userApi: UserApi;
  authApi: AuthApi;
  session: SessionState;
  tokens: TokenStore;
}): UserRepository {
  return {
    async fetchProfile() {
      const result = await safeApiCall(async () => toUser(await deps.userApi.me()));
      if (result.ok) deps.session.updateUser(result.value);
      return result;
    },
    // login / updateProfile / logout: call API -> map DTO -> update session -> return Result
  };
}
```

- One Repository per domain (User, Orders, Payments). Interface `<Domain>Repository` in `domain/repository/`, factory `create<Domain>Repository` in `data/repository/`.
- The Repository decides remote vs cache. Presentation never knows which. TanStack Query is the in-memory cache layer, used from ViewModels only.
- Business rules that span repositories go in a use case: `domain/usecase/<verb><Noun>UseCase.ts` exporting one function.

## B8. Dependency injection (`src/core/di/`)

- One `createDependencies(config)` function builds the graph once: `appConfig` -> `secureStorage` -> `tokenStore` -> `sessionStore` -> `httpClient` -> `<domain>Api` -> `<domain>Repository` -> use cases.
- `DependenciesProvider` (React context) passes the result down; `useDependencies()` reads it. Tests render with a provider holding fakes.
- Types are the INTERFACES, so tests swap implementations.
- No module-level mutable singletons, no service locators. The only module-level instances are the Zustand store hooks and the `QueryClient`, both created in `src/core/di/`.

## B9. Testing rules

- Unit-test every ViewModel hook and use case with fakes of Repository interfaces (`jest-expo` preset, `@testing-library/react-native` `renderHook`).
- Network: test `<domain>Api` and `safeApiCall` with MSW request handlers. Never hit a real server in tests.
- Security: test `TokenStore` with an in-memory `FakeSecureStorage`; mock `expo-secure-store` at the module boundary only.
- Component tests with RNTL queries by role/label/text (not test IDs unless needed). E2E (Maestro or Detox) for critical flows only (login, checkout).
- Test names describe behaviour: `it('shows content when the repository succeeds')`, grouped with `describe`.
- Fakes live in `src/test/fakes/` and are named `Fake<Interface>` / `createFake<Interface>()`.

## B10. Absolute prohibitions

- No `any`, no `@ts-ignore` / `@ts-expect-error` without a comment saying why, no non-null `!`, no `as` casts on API data.
- `tsconfig.json` extends `expo/tsconfig.base` with `"strict": true`, `"noUncheckedIndexedAccess": true`, `"exactOptionalPropertyTypes": true`.
- No business logic in components. No `fetch`, storage or SecureStore calls outside `src/core/` + `src/data/`.
- No secrets, tokens or passwords in code, logs, `AsyncStorage`, persisted stores, analytics or crash reports.
- No duplicate model types for the same concept.
- No class components, no legacy-architecture-only native modules (the app runs on the New Architecture).
- No deep imports from `react-native/Libraries/*` (they are type errors under the strict React Native API).
- No file over ~300 lines. Split by responsibility.
- No new dependency without stating why and asking first. Expo-managed packages are added with `npx expo install <pkg>` so versions match the SDK; run `npx expo install --check` after upgrades.

---

# PART C: HOW CLAUDE MUST WORK IN THIS REPO

1. Before writing any file, decide its layer using the tables above. If you cannot name the layer, stop and ask.
2. Create it in the exact folder the Structure section prescribes, with the exact naming rule.
3. Reuse existing types (`User`, `NetworkError`, `Result`, `safeApiCall`, `queryKeys`, Repositories, design-system components). Search before creating anything new.
4. Show the full set of files you will create (path + one-line purpose) before generating a new feature, then create them.
5. After creating files: run `npx tsc --noEmit`, `npx expo lint` and `npx jest` (and `npx expo-doctor` after dependency changes); fix errors and warnings, and report which layer rules you applied.
6. If a request would break a rule here (for example "call fetch directly in the component"), do not do it. Explain the rule and implement the compliant version instead.
7. Never modify `src/core/network` or `src/core/security` behavior as a side effect of a feature task. Propose the change separately.
8. When checking an Expo or React Native API, use the SDK version in `package.json`. Do not use APIs from a newer SDK than the project has.
