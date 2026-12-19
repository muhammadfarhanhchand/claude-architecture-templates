# CLAUDE.md — Layered architecture (Routes -> Controller -> Service -> Repository), Node.js / TypeScript / Express

> Every new file in this repo MUST follow this document. Part A = layered (MVC-style) rules. Part B = shared core (HTTP/API layer, security, models, user). Part C = how Claude works here.
>
> Stack: Node.js LTS, TypeScript (`strict: true`), Express, Zod (validation + env), Prisma (or another ORM behind repositories), pino (logging), Vitest + Supertest. ES modules.
> Using Fastify or NestJS instead? Keep every layer rule; only the router/controller syntax changes.

# PART A: LAYERED (MVC-STYLE) RULES

## A1. Roles

| Layer | Owns | Must NOT |
|---|---|---|
| **Route** | URL + method -> middleware chain -> controller method | contain logic, validate by hand, touch the DB |
| **Validator (schema)** | Zod schema for `body`, `params`, `query` of one endpoint | have side effects |
| **Controller** | HTTP boundary. Reads validated input + `req.user`, calls ONE service method, maps result to a response with a presenter | contain business rules, call the ORM, catch errors just to re-send them |
| **Service** | Business logic and workflows for one domain. Transactions, events, calls to integrations | import `express`, read `req`/`res`, return HTTP status codes |
| **Repository** | Data access for one aggregate. The only code that imports the ORM client | contain business rules, know about HTTP |
| **Model** | Domain types (`User`, `Order`) and pure functions on them | import Express, the ORM, or do I/O |
| **Presenter (View)** | Maps a domain model to the public JSON shape (`toUserResponse`) | leak internal fields (password hash, tokens) |

Data flow: `Route -> middlewares (auth, rate-limit, validate) -> Controller -> Service -> Repository -> DB -> Service -> Controller -> Presenter -> JSON`.

For server-rendered apps, the Presenter is replaced by a template (EJS/Handlebars/etc.) that only displays data. Same rules.

## A2. Folder structure

Organise by FEATURE (module), then by layer inside the module.

```
src/
├── app.ts                       (builds the Express app: middleware, routes, error handler. No listen())
├── server.ts                    (reads config, calls app.listen, graceful shutdown)
├── config/
│   └── env.ts                   (Zod-validated environment, see B6)
├── core/
│   ├── http/                    (asyncHandler.ts, validate.ts, responses.ts)
│   ├── errors/                  (AppError.ts, errorHandler.ts)
│   ├── security/                (see B3: auth.middleware.ts, password.ts, tokens.ts, rateLimit.ts)
│   ├── db/                      (prisma.ts client, transaction helper)
│   ├── logger/                  (logger.ts)
│   └── integrations/            (outgoing API clients, see B2)
├── modules/
│   ├── auth/
│   │   ├── auth.routes.ts
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   └── auth.schemas.ts
│   └── users/
│       ├── user.routes.ts
│       ├── user.controller.ts
│       ├── user.service.ts
│       ├── user.repository.ts
│       ├── user.schemas.ts
│       ├── user.model.ts
│       └── user.presenter.ts
├── container.ts                 (composition root, see B8)
└── types/express.d.ts           (adds req.user)
prisma/schema.prisma  prisma/migrations/
tests/
├── unit/                        (services with fake repositories)
├── integration/                 (Supertest against app.ts + test DB)
└── fakes/
```

Rules:
- One folder per domain module. A module exposes only its `*.routes.ts` and its service/repository interfaces; other modules import nothing else from it.
- Shared code goes to `core/`. `core/` never imports from `modules/`.

## A3. Naming

- Files: `<entity>.<layer>.ts` (`user.service.ts`, `order.repository.ts`).
- Classes/types: `UserController`, `UserService`, `UserRepository` (interface) + `PrismaUserRepository` (implementation), `UserResponse`, `UpdateProfileInput`.
- Schemas: `<action><Entity>Schema` (`updateProfileSchema`), inferred types `z.infer<typeof updateProfileSchema>`.
- REST paths plural kebab-case: `/api/v1/users/:id/payment-methods`.

## A4. Route + validation template

```ts
// modules/users/user.schemas.ts
import { z } from 'zod';

export const updateProfileSchema = {
  body: z.object({
    firstName: z.string().trim().min(1).max(100),
    lastName: z.string().trim().min(1).max(100),
    phone: z.string().trim().max(30).nullable().optional(),
  }).strict(),
};
export type UpdateProfileInput = z.infer<typeof updateProfileSchema.body>;

// modules/users/user.routes.ts
import { Router } from 'express';
import { asyncHandler } from '../../core/http/asyncHandler.js';
import { validate } from '../../core/http/validate.js';
import { requireAuth } from '../../core/security/auth.middleware.js';
import type { UserController } from './user.controller.js';
import { updateProfileSchema } from './user.schemas.js';

export function userRoutes(controller: UserController): Router {
  const router = Router();
  router.get('/me', requireAuth, asyncHandler(controller.getMe));
  router.patch('/me', requireAuth, validate(updateProfileSchema), asyncHandler(controller.updateMe));
  return router;
}
```

- Every route with input has a `validate(schema)` middleware. Schemas use `.strict()` so unknown fields are rejected (blocks mass assignment).
- Routes are mounted under a version prefix in `app.ts`: `app.use('/api/v1/users', userRoutes(container.userController))`.

## A5. Controller template

```ts
// modules/users/user.controller.ts
import type { Request, Response } from 'express';
import type { UserService } from './user.service.js';
import type { UpdateProfileInput } from './user.schemas.js';
import { toUserResponse } from './user.presenter.js';

export class UserController {
  constructor(private readonly users: UserService) {}

  getMe = async (req: Request, res: Response): Promise<void> => {
    const user = await this.users.getById(req.user!.id); // requireAuth guarantees req.user
    res.json({ data: toUserResponse(user) });
  };

  updateMe = async (req: Request, res: Response): Promise<void> => {
    const input = req.body as UpdateProfileInput; // already validated and parsed by validate()
    const user = await this.users.updateProfile(req.user!.id, input);
    res.json({ data: toUserResponse(user) });
  };
}
```

Controller rules:
- Methods are arrow properties (so `this` survives being passed to the router) and are wrapped by `asyncHandler` so rejected promises reach the error handler.
- No `try/catch` that only sends a response; throw `AppError`s from services and let `errorHandler` format them.
- The `!` on `req.user` is the ONE allowed non-null assertion, and only after `requireAuth`.

## A6. Service + Repository template

```ts
// modules/users/user.repository.ts
import type { User } from './user.model.js';

export interface UserRepository {
  findById(id: string): Promise<User | null>;
  findByEmail(email: string): Promise<(User & { passwordHash: string }) | null>;
  update(id: string, data: Partial<Pick<User, 'firstName' | 'lastName' | 'phone'>>): Promise<User>;
}

export class PrismaUserRepository implements UserRepository {
  constructor(private readonly db: PrismaClient) {}

  async findById(id: string): Promise<User | null> {
    const row = await this.db.user.findUnique({ where: { id } });
    return row ? toUser(row) : null;
  }
  // findByEmail / update: query -> map row to domain User (toUser) -> return
}

// modules/users/user.service.ts
export class UserService {
  constructor(private readonly users: UserRepository) {}

  async getById(id: string): Promise<User> {
    const user = await this.users.findById(id);
    if (!user) throw AppError.notFound('user_not_found', 'User not found');
    return user;
  }

  async updateProfile(id: string, input: UpdateProfileInput): Promise<User> {
    await this.getById(id);
    return this.users.update(id, { firstName: input.firstName, lastName: input.lastName, phone: input.phone ?? null });
  }
}
```

Service / Repository rules:
- Services depend on repository INTERFACES, receive plain typed inputs, return domain models. No `req`, `res`, status codes.
- Multi-step writes run in a transaction (`db.$transaction`) started by the service through a `UnitOfWork`/transaction helper from `core/db`.
- Repositories map ORM rows to domain models (`toUser(row)`). ORM types never leave the repository.
- Every list endpoint is paginated (cursor or `limit` + `offset` with a max `limit` of 100).

## A7. Presenter (View) template

```ts
// modules/users/user.presenter.ts
export interface UserResponse {
  id: string; email: string; firstName: string; lastName: string; fullName: string;
  phone: string | null; avatarUrl: string | null; role: string; status: string; createdAt: string;
}

export function toUserResponse(u: User): UserResponse {
  return {
    id: u.id, email: u.email, firstName: u.firstName, lastName: u.lastName,
    fullName: fullName(u), phone: u.phone, avatarUrl: u.avatarUrl,
    role: u.role, status: u.status, createdAt: u.createdAt.toISOString(),
  };
}
```

- Every response body is built by a presenter with an explicit field list. Never `res.json(row)`.

## A8. NEW FILE CHECKLIST (Node layered)

| You are creating | Put it in | Name | Must follow |
|---|---|---|---|
| A new endpoint | `modules/<m>/<m>.routes.ts` + controller method | REST verb + plural path | A4, A5 |
| Input validation | `modules/<m>/<m>.schemas.ts` | `<action><Entity>Schema` | A4 |
| Business logic | `modules/<m>/<m>.service.ts` | `<Entity>Service` | A6 |
| Database access | `modules/<m>/<m>.repository.ts` | `<Entity>Repository` + `Prisma<Entity>Repository` | A6 |
| Response shape | `modules/<m>/<m>.presenter.ts` | `to<Entity>Response` | A7 |
| Domain type | `modules/<m>/<m>.model.ts` | noun | B4 |
| Table/column change | `prisma/schema.prisma` + migration | `npx prisma migrate dev --name <change>` | B4 |
| Call to another API | `core/integrations/<vendor>/` | `<Vendor>Client` | B2 |
| Anything with tokens/secrets | `core/security/` | `<thing>.ts` | B3 |

Then: wire it in `container.ts`, add unit tests for the service (fake repository) and an integration test for the route, run `npm run typecheck && npm run lint && npm test`.

---

# PART B: SHARED CORE

These layers sit under the controllers. Services, repositories and models never import `express` and never see `req`/`res`.

## B1. Layer map and dependency direction

```
HTTP (routes, middleware, controllers, presenters)
   ->  Services (business logic)
      ->  Repositories | Integrations | Queue/Events
         ->  ORM / DB | Cache | External APIs
```

- Dependencies point DOWN only. `core/` never imports `modules/`. A repository never imports a service.
- Controllers never import the ORM client, `fetch`, or Redis directly.
- Every cross-layer dependency is passed through the constructor and typed as an interface.

## B2. API layer (incoming and outgoing HTTP)

**Incoming API (`core/http/`, `core/errors/`)**

| File | Responsibility |
|---|---|
| `app.ts` | order: `helmet()` -> `cors(allowlist)` -> `express.json({ limit: '100kb' })` -> request id + pino-http -> rate limiter -> routes -> 404 -> `errorHandler` |
| `asyncHandler.ts` | wraps async controller methods so rejections reach `next(err)` |
| `validate.ts` | runs Zod schemas on `body`/`params`/`query`, replaces them with parsed values, throws `AppError.validation` |
| `AppError.ts` | the one error class: `status`, `code`, `message`, optional `details`; factories `notFound`, `unauthorized`, `forbidden`, `conflict`, `validation` |
| `errorHandler.ts` | maps `AppError` to the error shape; anything else -> 500 with a generic message, full error logged |

Response conventions:
- Success: `{ "data": ... }`, lists `{ "data": [...], "meta": { "nextCursor": "..." } }`.
- Error (only produced by `errorHandler`):

```json
{ "error": { "code": "validation_failed", "message": "Invalid request", "details": [{ "path": "email", "message": "Required" }] } }
```

- Status codes: 200, 201 create, 204 delete, 400 malformed, 401, 403, 404, 409, 422 validation, 429, 500 (never with internals).

Skeleton:

```ts
export class AppError extends Error {
  constructor(
    readonly status: number,
    readonly code: string,
    message: string,
    readonly details?: unknown,
  ) { super(message); this.name = 'AppError'; }

  static notFound(code: string, message: string) { return new AppError(404, code, message); }
  static unauthorized(message = 'Unauthorized') { return new AppError(401, 'unauthorized', message); }
  static forbidden(message = 'Forbidden') { return new AppError(403, 'forbidden', message); }
  static conflict(code: string, message: string) { return new AppError(409, code, message); }
  static validation(details: unknown) { return new AppError(422, 'validation_failed', 'Invalid request', details); }
}

export const asyncHandler =
  (fn: (req: Request, res: Response, next: NextFunction) => Promise<unknown>): RequestHandler =>
  (req, res, next) => { fn(req, res, next).catch(next); };

export const errorHandler: ErrorRequestHandler = (err, req, res, _next) => {
  if (err instanceof AppError) {
    res.status(err.status).json({ error: { code: err.code, message: err.message, details: err.details } });
    return;
  }
  req.log.error({ err }, 'unhandled error');
  res.status(500).json({ error: { code: 'internal_error', message: 'Something went wrong' } });
};
```

**Outgoing HTTP (`core/integrations/<vendor>/`)**
- One client class per external API behind an interface, built with native `fetch` (or `undici`), base URL and key from `env`.
- Always set a timeout (`AbortSignal.timeout(10_000)`), retry only idempotent calls, map failures to `AppError` or a typed result. Tests stub the interface or use `msw`/`nock`.

## B3. Security layer (`core/security/`)

| File | Responsibility |
|---|---|
| `password.ts` | `hashPassword` / `verifyPassword` with argon2id (or bcrypt cost >= 12) |
| `tokens.ts` | sign/verify short-lived access JWT (e.g. 15 min) with `jose`; issue opaque refresh tokens stored HASHED in the DB, rotated on every use |
| `auth.middleware.ts` | `requireAuth` reads `Authorization: Bearer`, verifies, sets `req.user = { id, role }`; `requireRole(...roles)` |
| `rateLimit.ts` | global limiter + strict limiter for `/auth/*` keyed by IP + email |
| `crypto.ts` | AES-256-GCM helpers for sensitive columns, key from `env` |

Rules:
- Passwords: hashed with argon2id/bcrypt, never stored or logged in plain text, never returned in any response.
- Secrets only in environment variables, validated at startup by `config/env.ts`. `.env` is git-ignored; `.env.example` holds placeholders only (for example `JWT_SECRET=change-me`).
- JWT: explicit algorithm allowlist, verify `iss`/`aud`/`exp`, secret >= 32 random bytes. Never put personal data in the payload.
- Browser clients: refresh token in an `httpOnly`, `Secure`, `SameSite=Strict` cookie; access token in memory. Add CSRF protection if cookies authenticate state-changing requests.
- Authorization in the service: check that the resource belongs to `userId` (or role allows) before reading/updating. Never trust IDs from the body for ownership.
- Input: all input validated by Zod with `.strict()`. Never build SQL/queries by string concatenation; use the ORM or parameterised queries.
- `helmet()`, CORS allowlist from `env` (never `origin: '*'` with credentials), body size limits, `app.disable('x-powered-by')`, `app.set('trust proxy', 1)` only behind a known proxy.
- Same error for "user not found" and "wrong password". Lock out or slow down after repeated failures.
- Dependencies: `npm audit` in CI, lockfile committed, no install scripts from unknown packages.
- Never log `req.body` on auth routes, tokens, cookies or `Authorization` headers. Configure pino `redact`.

## B4. Model layer (`modules/<m>/<m>.model.ts`)

- Domain models are TypeScript types/interfaces with `readonly` fields, plus pure functions (`fullName(user)`, `isActive(user)`). No classes with I/O.
- Three shapes, never mixed: DB row (ORM type, stays in the repository), domain model, response (presenter output).
- Use string-literal unions for fixed sets (`type UserRole = 'admin' | 'member' | 'guest'`) and map unknown DB values safely.
- No `any`. Use `unknown` + Zod parsing at boundaries.
- Dates are `Date` in the domain, ISO strings in responses.
- Every schema change is a migration. Never edit an applied migration. Index foreign keys and filter columns.

## B5. User object (`modules/users/user.model.ts`)

`User` is the single representation of an account across the app.

```ts
export type UserRole = 'admin' | 'member' | 'guest';
export type AccountStatus = 'active' | 'suspended' | 'pending_verification';

export interface User {
  readonly id: string;
  readonly email: string;
  readonly firstName: string;
  readonly lastName: string;
  readonly phone: string | null;
  readonly avatarUrl: string | null;
  readonly role: UserRole;
  readonly status: AccountStatus;
  readonly createdAt: Date;
}

export const fullName = (u: User): string => `${u.firstName} ${u.lastName}`;
export const isActive = (u: User): boolean => u.status === 'active';

export interface AuthUser { readonly id: string; readonly role: UserRole } // what lives on req.user
```

Rules:
- Exactly one `User` type. Never create `UserDTO2`, `UserInfo`, `Profile` duplicates.
- `User` never contains `passwordHash` or tokens. Only `UserRepository.findByEmail` returns the hash, and only `AuthService` reads it.
- `req.user` is `AuthUser` (id + role). Services load the full `User` through the repository when they need it.
- `role` and `status` are never accepted from client input except in admin-only endpoints.

## B6. Error handling, logging, config

- Throw `AppError` for expected failures, let unexpected ones bubble to `errorHandler`. Never swallow errors with an empty `catch`.
- `process.on('unhandledRejection')` and `uncaughtException`: log and exit; the process manager restarts it.
- pino logger with request id, JSON in production, `redact: ['req.headers.authorization', 'req.headers.cookie', '*.password', '*.token']`. No `console.log` in committed code.
- `config/env.ts` parses `process.env` with Zod once at startup and exports a typed, frozen `env`. Startup fails fast on missing/invalid values. No `process.env.X` anywhere else.

```ts
const EnvSchema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  CORS_ORIGINS: z.string().transform((s) => s.split(',').map((o) => o.trim())),
});
export const env = Object.freeze(EnvSchema.parse(process.env));
```

- Graceful shutdown in `server.ts`: on `SIGTERM` stop accepting connections, finish in-flight requests, close DB pool.

## B7. Services and repositories (the only door to data)

- One service per domain, one repository per aggregate.
- Repositories return domain models; ORM types never leak.
- Caching lives in repositories or a decorator (`CachedUserRepository`), never in controllers.
- Slow side effects (email, webhooks, reports) go to a queue (e.g. BullMQ) with idempotent jobs.

## B8. Dependency injection (`src/container.ts`)

- Manual constructor injection in one composition root: `env` -> `logger` -> `prisma` -> repositories -> services -> controllers -> routes.
- `app.ts` exports `createApp(container)` so tests can build the app with fakes.
- No module-level mutable singletons except the DB client and logger created in `container.ts`. No service locators.

## B9. Testing rules

- Vitest (or Jest, pick one) + Supertest.
- Unit: every service method with fake repositories from `tests/fakes/`. No DB, no network.
- Integration: `createApp()` + Supertest against a real test database (Docker / Testcontainers), reset between tests. Cover success, 422, 401, 403, 404 per endpoint.
- External APIs stubbed (`msw`/`nock`). Never call real third-party services in tests.
- Name tests `describe('UserService.updateProfile') / it('throws user_not_found when the user does not exist')`.

## B10. Absolute prohibitions

- No `any`, no `// @ts-ignore`, no non-null `!` except `req.user!` after `requireAuth`.
- No business logic or DB access in routes or controllers.
- No `process.env` outside `config/env.ts`. No secrets, keys or real credentials in code, `.env.example`, tests or logs.
- No string-built SQL. No `res.json(dbRow)`.
- No `console.log`, no unhandled promises (`@typescript-eslint/no-floating-promises` on).
- No synchronous blocking work (`fs.*Sync`, `crypto.*Sync`, big JSON loops) in request handlers.
- No duplicate model types for the same concept.
- No file over ~300 lines.
- No new npm dependency without stating why and asking first.

---

# PART C: HOW CLAUDE MUST WORK IN THIS REPO

1. Before writing any file, decide its layer using the tables above. If you cannot name the layer, stop and ask.
2. Create it in the exact folder the Structure section prescribes, with the exact naming rule.
3. Reuse existing types (`User`, `AppError`, `validate`, `asyncHandler`, services, repositories). Search before creating anything new.
4. Show the full set of files you will create (path + one-line purpose) before generating a new feature, then create them.
5. After creating files: run `npm run typecheck`, `npm run lint` and `npm test`, fix failures, and report which layer rules you applied.
6. If a request would break a rule here (for example "query the DB from the route"), do not do it. Explain the rule and implement the compliant version instead.
7. Never change authentication, `core/security`, `config/env.ts` or applied migrations as a side effect of a feature task. Propose the change separately.
