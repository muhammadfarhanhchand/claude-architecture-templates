# Claude Architecture Templates

Ready-to-use `CLAUDE.md` rule files that make [Claude Code](https://claude.com/claude-code) generate code in one consistent architecture. There are templates for **iOS (Swift)**, **Android (Kotlin)**, **Flutter (Dart)**, **React Native (Expo + TypeScript)**, **Laravel (PHP)** and **Node.js (TypeScript)**. Each one includes the pattern rules, a folder structure, code templates, an **API/network layer**, a **security layer**, a **Model layer**, a single **User object**, dependency injection, error handling and testing rules. Every new file Claude creates follows the same structure.

Also included: an **Architecture Advisor** agent that reads your project description and recommends the pattern, the platform, and a tailored `CLAUDE.md`.

---

## What's inside

```
claude-architecture-templates/
├── templates/
│   ├── swift-mvc/CLAUDE.md       # iOS, UIKit, Model-View-Controller
│   ├── swift-mvvm/CLAUDE.md      # iOS, SwiftUI, Model-View-ViewModel
│   ├── swift-mvp/CLAUDE.md       # iOS, UIKit, Model-View-Presenter
│   ├── kotlin-mvvm/CLAUDE.md     # Android, Jetpack Compose + Hilt, MVVM
│   ├── kotlin-mvp/CLAUDE.md      # Android, XML Views + ViewBinding, MVP
│   ├── flutter-mvvm/CLAUDE.md    # iOS + Android, Flutter 3.50 + Riverpod 3, MVVM
│   ├── react-native-mvvm/CLAUDE.md # iOS + Android, Expo SDK 58 + TypeScript, hooks as ViewModels
│   ├── laravel-mvc/CLAUDE.md     # PHP, Laravel, MVC + Service + Repository
│   └── node-layered/CLAUDE.md    # Node.js, TypeScript + Express, Routes > Controller > Service > Repository
├── agent/
│   └── .claude/agents/architecture-advisor.md   # Claude Code subagent
├── web/
│   └── index.html                # Advisor web page (runs inside claude.ai)
├── docs/
│   ├── choosing-a-pattern.md     # which pattern for which platform
│   └── how-the-templates-work.md
├── LICENSE
└── README.md
```

## Quick start

1. Pick a template (see the table below).
2. Copy it into the root of your project as `CLAUDE.md`:

   ```bash
   cp templates/kotlin-mvvm/CLAUDE.md   /path/to/YourAndroidApp/CLAUDE.md
   cp templates/flutter-mvvm/CLAUDE.md  /path/to/your_flutter_app/CLAUDE.md
   cp templates/react-native-mvvm/CLAUDE.md /path/to/your-expo-app/CLAUDE.md
   cp templates/laravel-mvc/CLAUDE.md   /path/to/your-laravel-app/CLAUDE.md
   cp templates/node-layered/CLAUDE.md  /path/to/your-node-api/CLAUDE.md
   cp templates/swift-mvvm/CLAUDE.md    /path/to/YourApp/CLAUDE.md
   ```

3. Open the project with Claude Code and ask for a feature:

   > Create a Profile screen / endpoint that shows the user's name and lets them edit it.

   Claude reads `CLAUDE.md`, decides the layer for each file, puts it in the right folder, reuses `User`, the API client and the Repository, and adds tests.

## Which template?

| Template | Platform | UI / framework | Best for | Files per feature |
|---|---|---|---|---|
| **swift-mvc** | iOS | UIKit | Small apps, prototypes, 1-3 developers | 3 (Model, View, Controller) |
| **swift-mvvm** | iOS | SwiftUI | Most modern iOS apps | 2 (View, ViewModel) |
| **swift-mvp** | iOS | UIKit | Testable logic with a passive View | 6 (contracts, Presenter, View, ViewData, Assembly) |
| **kotlin-mvvm** | Android | Jetpack Compose | New Android apps (Google's recommended architecture) | 3 (Screen, ViewModel, UiState) |
| **kotlin-mvp** | Android | XML Views + Fragments | Existing View-based apps, testable logic without Compose | 4 + layout (Contract, Presenter, Fragment, ViewData) |
| **flutter-mvvm** | iOS + Android (+ web/desktop) | Flutter 3.50, Riverpod 3, go_router, Dio | One codebase, custom UI, fast cross-platform apps | 3 (Screen, ViewModel, UiState) |
| **react-native-mvvm** | iOS + Android | Expo SDK 58 (React Native 0.88), Expo Router, TanStack Query | JS/TS teams, sharing code or types with a React web app | 3 (Screen, use...ViewModel hook, State) |
| **laravel-mvc** | Backend / web | Laravel (API and/or Blade) | REST APIs and web apps in PHP | Controller, Form Request, Service, Repository, Resource |
| **node-layered** | Backend | Express + TypeScript | REST APIs in Node.js | routes, schemas, controller, service, repository, presenter |

Not sure? See [docs/choosing-a-pattern.md](docs/choosing-a-pattern.md), or use the Architecture Advisor below.

A typical full-stack setup: `swift-mvvm` for iOS + `kotlin-mvvm` for Android (or one `flutter-mvvm` / `react-native-mvvm` app for both) + `laravel-mvc` **or** `node-layered` for the API. They all use the same `User` fields, so the apps and the backend line up.

## What every template contains

**Part A: Pattern rules**
- Role of each layer and what it must not do
- Full folder structure
- Naming conventions
- Code templates for the pattern's classes (ViewModel / Presenter / Controller / Service / Repository / View)
- A **new-file checklist**: which folder, which name, which rules

**Part B: Shared core**
- **Network / API layer:** mobile: API client, endpoints, error type, auth interceptor, DTOs. Backend: versioned routes, one response and error shape, outgoing HTTP clients
- **Security layer:** mobile: Keychain / Android Keystore (`flutter_secure_storage`, `expo-secure-store` in the cross-platform templates), token store, certificate pinning, biometrics, session manager. Backend: authentication (Sanctum / JWT), password hashing, authorization, validation, rate limiting, secrets handling
- **Model layer:** immutable domain models, DTO/row to Model mapping
- **User object:** exactly one `User` type plus the auth token
- Repositories, dependency injection, error handling, logging, config
- Testing rules and a list of prohibitions

Part B is identical across the templates of the same platform (the three Swift ones, the two Kotlin ones), so you can switch patterns without rewriting the core. Flutter and React Native have their own Part B with the same layers, the same `User` fields and the same error kinds.

**Part C: How Claude must work**
- Decide the layer before writing a file
- Reuse existing types, list files before creating them
- Build, lint and test afterwards
- Refuse requests that break the rules and implement the compliant version

## Architecture Advisor (agent)

Describe your project and get a recommended pattern, platform, implementation plan and a `CLAUDE.md`.

**As a Claude Code subagent**

```bash
mkdir -p /path/to/YourApp/.claude/agents
cp agent/.claude/agents/architecture-advisor.md /path/to/YourApp/.claude/agents/
```

Then in Claude Code:

> Use the architecture-advisor agent. My project is a food delivery app with login, live tracking and payments. Team of 2, iOS and Android, Laravel backend.

**As a web page**

`web/index.html` is a single-file page. The Claude-powered answers work when it is opened as an artifact in claude.ai. Opened as a plain file it falls back to a simple rule-based answer.

## Customising

- The `User` fields, endpoints, package names (`com.company.project`) and config values are placeholders. Edit them to match your project.
- Library choices (Hilt, Retrofit, Riverpod, Dio, TanStack Query, Zustand, Sanctum, Prisma, Zod, Vitest...) are defaults. If your project uses something else, change the names in the template and keep the layer rules.
- Add project-specific rules at the bottom of `CLAUDE.md` (localisation, analytics, feature flags).
- No template contains real secrets. Every key, URL and password shown is a placeholder.
- SDK versions were checked in December 2026 (Flutter 3.50.3 / Dart 3.14, Expo SDK 58 / React Native 0.88 / React 19.3, TypeScript 7). Expo SDK 59 (React Native 0.89) is due in January 2027; the rules do not change, only the version line.
- Not included yet: VIPER, React for the web.

## A note on the code

The code blocks are skeletons that show the shape of each layer, not a finished app. Self-contained parts were syntax- or type-checked (PHP with `php -l`, TypeScript with `tsc --strict`, the Kotlin core models and network helpers with `kotlinc` against stubs, the Flutter core and ViewModel with `dart analyze` (Dart 3.14, Dio, Riverpod 3), the React Native core and ViewModel hook with `tsc` 7 strict against Zod 4 and TanStack Query 5), but the snippets have not been built inside a full Android, Flutter, Expo, Laravel or Node project.

## Contributing

Issues and pull requests are welcome. Keep Part B identical across templates of the same platform, and keep code skeletons compilable.

## Author

Developed by **Muhammad Farhan**.

- LinkedIn: [linkedin.com/in/muhammedfarhan](https://www.linkedin.com/in/muhammedfarhan/)
- Email: [farhan.chnd88@gmail.com](mailto:farhan.chnd88@gmail.com)

### My apps

These templates come from building real apps. Try them out:

- [App Store (iOS)](https://apps.apple.com/us/developer/ali-naveed/id6803209852)
- [Google Play (Android)](https://play.google.com/store/apps/collection/cluster?gsr=SmxqLFE2c0QzZndyclROaWJkK2J3RDZUNmRJK2VjTTM4TGRyenB6QmtGMTJ5eWM9sgI4ChsKF2NvbS5pbmhvdXNlYXBwLm5hbWF6bm93EAcSFwgBEhM2MjI1MjQ3MTkyMzI5NDgyMjEwGACwEgA%3D:S:ANO1ljKOkkx7VKTDDenpEmIr8Ta-ZgYjTA)

## License

MIT. See [LICENSE](LICENSE).
