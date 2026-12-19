# CLAUDE.md — MVC + Service + Repository, PHP / Laravel

> Every new file in this repo MUST follow this document. Part A = MVC + Service/Repository rules. Part B = shared core (HTTP/API layer, security, models, user). Part C = how Claude works here.
>
> Stack: PHP 8.3+, Laravel 11+ (slim `bootstrap/app.php` structure), Eloquent, Sanctum, Form Requests, API Resources, Pest (or PHPUnit), Laravel Pint, Larastan.
> Works for a JSON API, a Blade web app, or both. Sections marked *(web)* apply only when the app renders Blade views.

# PART A: MVC + SERVICE + REPOSITORY RULES

## A1. Roles

| Layer | Owns | Must NOT |
|---|---|---|
| **Model** | Eloquent model: table, `$fillable`, casts, relationships, scopes, accessors (Part B4) | call HTTP, send mail, read `request()`, contain multi-step business workflows |
| **View** | API: `JsonResource` classes. *(web)* Blade templates and components | run queries, call services, contain business rules (`@if($user->orders()->count() > 3)` is forbidden) |
| **Controller** | HTTP boundary. Receives a validated Form Request, calls ONE service method, returns a Resource / view / redirect | validate inline, run Eloquent queries, contain business logic, be longer than ~7 methods |
| **Form Request** | Validation rules + `authorize()` for one action | do side effects |
| **Service** | Business logic and workflows for one domain (`OrderService`). Wraps multi-step writes in a DB transaction. Fires events | read `request()`/session, return HTTP responses or views |
| **Repository** | Data access for one aggregate. The only place that builds Eloquent queries | contain business rules, know about HTTP |

Data flow: `Route -> Middleware -> FormRequest (validate + authorize) -> Controller -> Service -> Repository -> Model/DB -> Service -> Controller -> Resource/View`.

Keep it pragmatic: simple CRUD with no business rules may skip the Service and call the Repository from the Controller. Once a second step appears (mail, event, payment, another table), add the Service.

## A2. Folder structure

```
app/
├── Http/
│   ├── Controllers/
│   │   ├── Api/V1/               (UserController.php, AuthController.php ...)
│   │   └── Web/                  (web) ProfileController.php ...
│   ├── Requests/                 (Auth/LoginRequest.php, User/UpdateProfileRequest.php ...)
│   ├── Resources/                (UserResource.php ...)
│   └── Middleware/               (ForceJsonResponse.php, SecurityHeaders.php ...)
├── Models/                       (User.php, Order.php ...)
├── Services/                     (UserService.php, AuthService.php ...)
├── Repositories/
│   ├── Contracts/                (UserRepositoryInterface.php ...)
│   └── Eloquent/                 (EloquentUserRepository.php ...)
├── DTOs/                         (UpdateProfileData.php ...)
├── Enums/                        (UserRole.php, AccountStatus.php)
├── Events/  Listeners/  Jobs/  Mail/  Notifications/
├── Policies/                     (UserPolicy.php ...)
├── Exceptions/                   (DomainException.php, InvalidCredentialsException.php ...)
├── Integrations/                 (outgoing API clients, see B2)
└── Providers/
    ├── AppServiceProvider.php
    └── RepositoryServiceProvider.php
bootstrap/app.php                 (routing, middleware, exception rendering)
config/  database/ (migrations/, factories/, seeders/)
resources/views/                  (web) Blade: layouts/, components/, <feature>/
routes/api.php  routes/web.php
tests/Feature/  tests/Unit/
```

Rules:
- Group by LAYER (Laravel convention), and inside each layer by domain subfolder when a domain has more than ~3 classes (`Services/Billing/`, `Requests/Billing/`).
- API controllers are versioned (`Api/V1`). Never break a released version; add `V2`.

## A3. Naming

- `<Model>Controller` (resourceful: `index`, `store`, `show`, `update`, `destroy`), single-action controllers use `__invoke`.
- `<Verb><Model>Request` (`StoreOrderRequest`, `UpdateProfileRequest`), `<Model>Resource`, `<Domain>Service`, `<Model>RepositoryInterface` + `Eloquent<Model>Repository`, `<Model>Policy`, `<Model>Factory`.
- Events in past tense (`OrderPlaced`), Jobs as commands (`SendInvoice`), Listeners as actions (`SendOrderConfirmation`).
- Tables plural snake_case, columns snake_case, models singular StudlyCase.

## A4. Controller template

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Api\V1;

use App\Http\Controllers\Controller;
use App\Http\Requests\User\UpdateProfileRequest;
use App\Http\Resources\UserResource;
use App\Services\UserService;
use Illuminate\Http\Request;

final class ProfileController extends Controller
{
    public function __construct(private readonly UserService $users) {}

    public function show(Request $request): UserResource
    {
        return new UserResource($request->user());
    }

    public function update(UpdateProfileRequest $request): UserResource
    {
        $user = $this->users->updateProfile($request->user(), $request->toData());

        return new UserResource($user);
    }
}
```

Controller rules:
- Constructor-inject services. Type-hint a Form Request for every write action.
- One service call per action, then return. No `if` business logic, no `DB::`, no `Model::query()`.
- Authorization through Policies (`$this->authorize()` / `Gate` / `authorize()` in the Form Request / `can` middleware), never by hand-written role checks.
- Return types are always declared (`UserResource`, `JsonResponse`, `RedirectResponse`, `View`).

## A5. Form Request + DTO template

```php
final class UpdateProfileRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()?->can('update', $this->user()) ?? false;
    }

    /** @return array<string, mixed> */
    public function rules(): array
    {
        return [
            'first_name' => ['required', 'string', 'max:100'],
            'last_name'  => ['required', 'string', 'max:100'],
            'phone'      => ['nullable', 'string', 'max:30'],
        ];
    }

    public function toData(): UpdateProfileData
    {
        return UpdateProfileData::fromArray($this->validated());
    }
}

final readonly class UpdateProfileData
{
    public function __construct(
        public string $firstName,
        public string $lastName,
        public ?string $phone,
    ) {}

    /** @param array<string, mixed> $data */
    public static function fromArray(array $data): self
    {
        return new self($data['first_name'], $data['last_name'], $data['phone'] ?? null);
    }
}
```

- Only `$request->validated()` (or a DTO built from it) goes deeper than the controller. Never `$request->all()`.

## A6. Service + Repository template

```php
final class UserService
{
    public function __construct(private readonly UserRepositoryInterface $users) {}

    public function updateProfile(User $user, UpdateProfileData $data): User
    {
        return DB::transaction(function () use ($user, $data): User {
            $updated = $this->users->update($user, [
                'first_name' => $data->firstName,
                'last_name'  => $data->lastName,
                'phone'      => $data->phone,
            ]);
            event(new ProfileUpdated($updated));

            return $updated;
        });
    }
}

interface UserRepositoryInterface
{
    public function findById(int $id): ?User;
    public function findByEmail(string $email): ?User;
    /** @param array<string, mixed> $attributes */
    public function update(User $user, array $attributes): User;
}

final class EloquentUserRepository implements UserRepositoryInterface
{
    public function findById(int $id): ?User { return User::query()->find($id); }
    public function findByEmail(string $email): ?User { return User::query()->where('email', $email)->first(); }
    public function update(User $user, array $attributes): User { $user->update($attributes); return $user->refresh(); }
}
```

Service / Repository rules:
- Services take models, DTOs and scalars; return models, collections or DTOs. Never `Request`, never `Response`.
- Multi-step writes use `DB::transaction()`. Side effects that can be slow (mail, webhooks, PDFs) go to queued Jobs/Listeners.
- Services throw domain exceptions (`InvalidCredentialsException`), not HTTP exceptions.
- Repositories are bound in `RepositoryServiceProvider` (`$this->app->bind(UserRepositoryInterface::class, EloquentUserRepository::class)`).
- Eager-load relations the caller needs (`with()`), paginate every list (`paginate()` / `cursorPaginate()`). No N+1: enable `Model::preventLazyLoading(! app()->isProduction())`.

## A7. View rules

**API Resource**

```php
final class UserResource extends JsonResource
{
    /** @return array<string, mixed> */
    public function toArray(Request $request): array
    {
        return [
            'id'         => $this->id,
            'email'      => $this->email,
            'first_name' => $this->first_name,
            'last_name'  => $this->last_name,
            'full_name'  => $this->full_name,
            'phone'      => $this->phone,
            'avatar_url' => $this->avatar_url,
            'role'       => $this->role->value,
            'status'     => $this->status->value,
            'created_at' => $this->created_at?->toIso8601String(),
        ];
    }
}
```

- Every API response goes through a Resource. Never return a raw model or `->toArray()` (it can leak hidden columns added later).
- Use `whenLoaded()` for relations so Resources never trigger queries.

**(web) Blade**
- Views only display. Data is prepared by the controller/service and passed as variables or view models.
- Use Blade components (`resources/views/components/`) for repeated UI.
- Always `{{ }}` (escaped). `{!! !!}` only for trusted, sanitised HTML, with a comment saying why.
- Every form has `@csrf` and the right `@method`.

## A8. NEW FILE CHECKLIST (Laravel)

| You are creating | Put it in | Name / command | Must follow |
|---|---|---|---|
| A new endpoint | `routes/api.php` + `Http/Controllers/Api/V1/` | `php artisan make:controller Api/V1/<M>Controller --api` | A4 |
| Validation for a write | `Http/Requests/<Domain>/` | `make:request <Verb><M>Request` | A5 |
| Response shape | `Http/Resources/` | `make:resource <M>Resource` | A7 |
| Business logic | `Services/` | `<Domain>Service` | A6 |
| Queries | `Repositories/Contracts` + `Repositories/Eloquent` | `<M>RepositoryInterface`, `Eloquent<M>Repository` | A6, bind in provider |
| A table | `database/migrations/` | `make:model <M> -mf` (model + migration + factory) | B4 |
| Permission rules | `Policies/` | `make:policy <M>Policy --model=<M>` | B3 |
| Slow side effect | `Jobs/` or `Listeners/` | `make:job`, `make:listener` | queued |
| Call to another API | `Integrations/<Vendor>/` | `<Vendor>Client` | B2 |
| *(web)* page | `resources/views/<feature>/` | `<action>.blade.php` | A7 |

Then: add a Feature test for the endpoint (happy path, validation error, unauthorized, forbidden) and Unit tests for the Service, run `php artisan test`, `vendor/bin/pint`, `vendor/bin/phpstan analyse`.

---

# PART B: SHARED CORE

These layers sit under the controllers. Services, repositories and models never read the current HTTP request and never return HTTP responses.

## B1. Layer map and dependency direction

```
HTTP (routes, middleware, controllers, requests, resources, views)
   ->  Services (business logic)
      ->  Repositories | Integrations | Jobs/Events
         ->  Eloquent Models | Database | Cache | External APIs
```

- Dependencies point DOWN only. A Model never calls a Service; a Service never calls a Controller.
- Controllers never touch Eloquent queries, `DB::`, `Http::` or `Cache::` directly.
- Every cross-layer dependency is constructor-injected (an interface for repositories and integrations). No `app()` / `resolve()` calls inside business code; no facades in Services except `DB::transaction`, `Event`, `Log` and `Cache`.

## B2. API layer (incoming and outgoing HTTP)

**Incoming API**

| Piece | Responsibility |
|---|---|
| `routes/api.php` | versioned groups: `Route::prefix('v1')->middleware(['auth:sanctum', 'throttle:api'])->group(...)` |
| `bootstrap/app.php` | registers middleware and renders exceptions as JSON for `api/*` |
| `ForceJsonResponse` middleware | sets `Accept: application/json` on API routes |
| `SecurityHeaders` middleware | HSTS, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, CSP *(web)* |
| `Http/Resources/` | the only response shape |

Response conventions:
- Success: the Resource (`{ "data": { ... } }`), lists paginated with `meta` + `links`.
- Error: one shape for every error, produced only by the exception handler:

```json
{ "error": { "code": "validation_failed", "message": "The given data was invalid.", "details": { "email": ["The email field is required."] } } }
```

- Status codes: 200 read/update, 201 create, 204 delete, 401 unauthenticated, 403 forbidden, 404 not found, 409 conflict, 422 validation, 429 throttled, 500 never with details.
- Route model binding for `{user}`-style parameters. Scope child bindings (`->scopeBindings()`).

**Outgoing HTTP (`app/Integrations/<Vendor>/`)**

```php
interface PaymentGateway
{
    public function charge(Money $amount, string $customerRef): PaymentResult;
}

final class StripeLikeClient implements PaymentGateway
{
    public function __construct(private readonly HttpFactory $http, private readonly array $config) {}

    public function charge(Money $amount, string $customerRef): PaymentResult
    {
        $response = $this->http->baseUrl($this->config['base_url'])
            ->withToken($this->config['secret'])
            ->timeout(10)->retry(2, 200, throw: false)
            ->post('/charges', ['amount' => $amount->cents, 'customer' => $customerRef]);

        if ($response->failed()) {
            throw new IntegrationException('payment_failed', $response->status());
        }

        return PaymentResult::fromArray($response->json());
    }
}
```

- One client class per external API, behind an interface, configured from `config/services.php`. Always set a timeout. Tests use `Http::fake()`.

## B3. Security layer

| Concern | Rule |
|---|---|
| Authentication | Sanctum. SPA = cookie session + CSRF; mobile/3rd party = personal access tokens with abilities and expiry (`config/sanctum.php` `expiration`). |
| Passwords | `Hash::make()` (bcrypt/argon2id). `'password' => 'hashed'` cast on `User`. Validate with `Password::defaults()` (min 8, mixed case, numbers, `uncompromised()`). |
| Authorization | Policies for every model a user can act on. Never trust IDs from the client: scope queries to the current user or authorize. |
| Validation | Every write goes through a Form Request. Only `validated()` data reaches services. |
| Mass assignment | `$fillable` on every model. Never `$guarded = []`. Never `Model::unguard()`. |
| SQL injection | Eloquent / query builder bindings only. `DB::raw` / `whereRaw` only with bound parameters, never string concatenation. |
| XSS / CSRF *(web)* | `{{ }}` escaping, `@csrf` on forms, CSP header. |
| Rate limiting | `RateLimiter::for('api', ...)` and a stricter `login` limiter keyed by email + IP. |
| Secrets | Only in `.env` (git-ignored) and read only through `config()` files. `env()` is called only inside `config/*.php`. `.env.example` holds placeholders, never real values. |
| Encryption | `encrypted` casts for sensitive columns (national ID, tokens from 3rd parties). `APP_KEY` never committed. |
| Transport | `URL::forceScheme('https')` in production, HSTS, secure + http-only + SameSite cookies (`config/session.php`). |
| Production | `APP_DEBUG=false`, `APP_ENV=production`, `php artisan config:cache route:cache view:cache`. |
| Logging | Never log passwords, tokens, full card numbers or `$request->all()`. Use `$hidden` and `Log::withContext(['user_id' => ...])`. |
| File uploads | Validate `mimes`, `max`; store on a non-public disk with generated names; serve via signed/temporary URLs. |

Auth service skeleton:

```php
final class AuthService
{
    public function __construct(private readonly UserRepositoryInterface $users) {}

    /** @return array{user: User, token: string} */
    public function login(string $email, string $password, string $deviceName): array
    {
        $user = $this->users->findByEmail($email);

        if ($user === null || ! Hash::check($password, $user->password)) {
            throw new InvalidCredentialsException();   // same message for both cases
        }
        if ($user->status !== AccountStatus::Active) {
            throw new AccountNotActiveException();
        }

        $token = $user->createToken($deviceName, ['*'], now()->addDays(30))->plainTextToken;

        return ['user' => $user, 'token' => $token];
    }

    public function logout(User $user): void
    {
        $user->currentAccessToken()?->delete();
    }
}
```

## B4. Model layer (`app/Models/`)

- Every model: `declare(strict_types=1)`, `$fillable`, `casts()` method, relationship return types, `HasFactory`.
- Enum columns use backed PHP enums via casts. Dates cast to `datetime`/`immutable_datetime`.
- Accessors/mutators with `Attribute::make()` for derived values (`fullName`). No queries in accessors.
- Local scopes (`scopeActive`) for reusable filters; repositories compose them.
- Business workflows do NOT live in models. Small invariants (`isActive()`) may.
- Every schema change is a new migration. Never edit a migration that has run in production. Add indexes for foreign keys and columns used in `where`.
- Soft deletes only where the domain needs restore/audit.

## B5. User object (`app/Models/User.php`, `app/Enums/`)

`User` is the single representation of an account across the app.

```php
final class User extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable;

    protected $fillable = ['email', 'first_name', 'last_name', 'phone', 'avatar_url', 'password'];

    protected $hidden = ['password', 'remember_token'];

    protected function casts(): array
    {
        return [
            'email_verified_at' => 'datetime',
            'password'          => 'hashed',
            'role'              => UserRole::class,
            'status'            => AccountStatus::class,
        ];
    }

    protected function fullName(): Attribute
    {
        return Attribute::make(get: fn (): string => "{$this->first_name} {$this->last_name}");
    }

    public function isActive(): bool
    {
        return $this->status === AccountStatus::Active;
    }
}

enum UserRole: string { case Admin = 'admin'; case Member = 'member'; case Guest = 'guest'; }

enum AccountStatus: string { case Active = 'active'; case Suspended = 'suspended'; case PendingVerification = 'pending_verification'; }
```

Rules:
- Exactly one `User` model and one `users` table. Profile-like extras go in a related model (`UserProfile`), never a second user type.
- `role` and `status` are NOT in `$fillable`; only an admin service changes them explicitly.
- The current user comes from `$request->user()` in controllers and is passed into services as an argument. Services never call `auth()->user()`.
- `password` and tokens never appear in a Resource, log, event payload or exception message.

## B6. Error handling, logging, config

- Domain exceptions extend `App\Exceptions\DomainException` with a `code` string and HTTP status. Map them to the error shape (B2) in `bootstrap/app.php` `->withExceptions(...)`.
- Never expose stack traces or SQL in API errors. `report()` the original, return a safe message.
- `Log` channels configured in `config/logging.php`; structured context, no personal data.
- All settings live in `config/*.php` reading `env()`. Business code reads `config('services.payments.base_url')`, never `env()`.

## B7. Services and repositories (the only door to data)

- One Service per domain, one Repository per aggregate root.
- Repositories return models/collections/paginators; Services return models or DTOs.
- Caching (`Cache::remember`) lives in the repository or a decorator (`CachedUserRepository`), never in controllers.
- Queues: anything over ~200 ms that the user does not need to wait for becomes a Job. Jobs are idempotent and retry-safe.

## B8. Dependency injection

- Laravel service container with constructor injection. Bind interfaces in `RepositoryServiceProvider` / `AppServiceProvider`.
- Use `singleton` only for stateless clients. No static state, no global helpers that hide dependencies.

## B9. Testing rules

- Pest (or PHPUnit, pick one). `RefreshDatabase`, model factories for all data. SQLite in memory or a test database; never a real external service.
- Feature test per endpoint: success, 422 validation, 401 unauthenticated, 403 forbidden, 404. Use `Sanctum::actingAs($user)`.
- Unit test per Service with a fake or mocked repository.
- External APIs: `Http::fake()`. Mail/Queue/Event: `Mail::fake()`, `Queue::fake()`, `Event::fake()`.
- Name tests `it('returns 403 when updating another user')`.

## B10. Absolute prohibitions

- No business logic or queries in controllers, Blade views or routes files (no closures in routes except trivial redirects).
- No `$request->all()` into `create`/`update`. No `$guarded = []`.
- No `env()` outside `config/`. No secrets, keys or real credentials in code, `.env.example`, tests or logs.
- No raw SQL with interpolated input. No `{!! !!}` with user input.
- No `dd()`, `dump()`, `var_dump()` or `ray()` in committed code.
- No N+1 queries; no unpaginated lists.
- No duplicate model for the same concept.
- No file over ~300 lines, no controller over ~7 actions.
- No new Composer package without stating why and asking first.

---

# PART C: HOW CLAUDE MUST WORK IN THIS REPO

1. Before writing any file, decide its layer using the tables above. If you cannot name the layer, stop and ask.
2. Create it in the exact folder the Structure section prescribes, preferably with the matching `php artisan make:*` command, using the naming rule.
3. Reuse existing types (`User`, enums, Services, Repositories, Resources, Policies). Search before creating anything new.
4. Show the full set of files you will create (path + one-line purpose) before generating a new feature, then create them.
5. After creating files: run `php artisan test`, `vendor/bin/pint`, and `vendor/bin/phpstan analyse` (if installed), fix failures, and report which layer rules you applied.
6. If a request would break a rule here (for example "just query the DB in the controller"), do not do it. Explain the rule and implement the compliant version instead.
7. Never change authentication, middleware, `config/` security settings or existing migrations as a side effect of a feature task. Propose the change separately.
