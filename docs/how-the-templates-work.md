# How the templates work

Claude Code reads a file named `CLAUDE.md` in the project root at the start of every session and treats it as standing instructions.

Each template is built from three parts:

1. **Part A, pattern rules.** What each layer owns, the folder structure, naming, code templates, and a new-file checklist.
2. **Part B, shared core.** Network/API, security, models, the User object, repositories, DI, errors, logging, config, tests and prohibitions. Identical across templates of the same platform (Swift MVC/MVVM/MVP, Kotlin MVVM/MVP) so you can switch patterns without rewriting the core. The Flutter and React Native templates have their own cross-platform version of Part B, and the Laravel and Node templates have their own backend version. All of them share the same `User` fields.
3. **Part C, working rules for Claude.** A fixed procedure for creating files so the output stays consistent.

## The new-file procedure

When you ask for something new, Claude should:

1. Decide which layer each file belongs to.
2. Place it in the folder the structure prescribes, using the naming rule.
3. Reuse existing types (`User`, `Endpoint`, Repositories) instead of creating duplicates.
4. List the files it will create, then create them.
5. Build, lint and run tests (`xcodebuild`, `./gradlew`, `flutter analyze && flutter test`, `npx tsc --noEmit && npx jest`, `php artisan test`, `npm test`), fix warnings.
6. Decline instructions that break the rules and implement the compliant version.

## Switching patterns

Replace the `CLAUDE.md` in your project root. Within one platform Part B is identical, so only the screen layer needs to change.

## Monorepos

Claude Code also reads `CLAUDE.md` files in subfolders when it works there. In a repo with `ios/`, `android/` and `backend/` (or `mobile/` for a Flutter or React Native app plus `backend/`), put the matching template in each folder and keep a short root `CLAUDE.md` that says which folder is which.

## Adapting to your project

- Edit the `User` model and endpoints to match your API. Keep the `User` fields the same on mobile and backend.
- Replace placeholder package names, URLs and config keys. Never paste real secrets into `CLAUDE.md`.
- Add project-specific rules at the bottom of `CLAUDE.md` (for example localisation or analytics).
- Keep the file under a few hundred lines per section so it stays easy for Claude to follow.
