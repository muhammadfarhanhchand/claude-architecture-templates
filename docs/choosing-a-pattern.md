# Choosing a pattern

## Mobile and UI patterns

| Pattern | Pick it when | Avoid it when |
|---|---|---|
| **MVC** | Small app or prototype, 1-3 developers, few screens, UIKit, speed matters most | Screens carry heavy logic (controllers become massive), strict testing is required |
| **MVVM** | Default for modern apps. Declarative UI (SwiftUI, Jetpack Compose, Flutter, React hooks), medium complexity, testable logic | One-screen apps (overkill), or large teams needing hard module boundaries |
| **MVP** | Imperative UI (UIKit, Android XML Views), you want testable logic without a binding framework, passive views | Declarative UI, where binding is native and MVVM fits better |
| **VIPER** | Large team, large long-lived app, strict separation, high test coverage mandate | Small teams or MVPs. It adds heavy boilerplate (5+ files per screen) |

## Backend patterns

| Pattern | Pick it when | Avoid it when |
|---|---|---|
| **MVC + Service + Repository** (Laravel) | PHP team, CRUD-heavy APIs or web apps, you want batteries included (auth, queues, mail, ORM) | Very small scripts (plain controllers are enough) |
| **Layered: Routes > Controller > Service > Repository** (Node) | JS/TS team, REST APIs, real-time features, sharing types with a TypeScript frontend | You need a big framework's conventions out of the box (consider NestJS, which uses the same layers) |

Simple CRUD with no business rules may skip the Service layer. Add it as soon as a second step appears (mail, payment, events, a second table).

## Rules of thumb

- Declarative UI (SwiftUI, Jetpack Compose, Flutter, React) -> **MVVM**.
- UIKit and a small app -> **MVC**.
- UIKit or Android XML Views and you want testable logic -> **MVP** or **MVVM**.
- One codebase for iOS + Android, custom UI -> **Flutter MVVM** (Riverpod Notifiers as ViewModels). Bloc/Cubit is an MVVM variant; pick one.
- JS/TS team, or sharing code with a React web app -> **React Native MVVM** (Expo, custom hooks as ViewModels).
- New Android app -> **Kotlin MVVM with Compose**. Existing XML app -> **Kotlin MVP** (or MVVM with ViewModel + StateFlow).
- MVC on Android (Activity as Controller) is not recommended: Activities hold too much and cannot be unit-tested. No template is provided for it.
- UIKit and a big team -> **VIPER**.
- Solo developer or MVP -> avoid VIPER.
- PHP backend -> **Laravel MVC + Service + Repository**. Node backend -> **layered**.

## Platform notes

- **Swift (SwiftUI / UIKit):** Apple-only apps, best native performance, deep Apple APIs.
- **Kotlin (Android):** Android-only apps, best native performance, Jetpack libraries, Google's recommended app architecture (UI layer + data layer + optional domain layer).
- **React Native (Expo):** mobile with a JS/TS team or web code sharing. Custom hooks act as ViewModels, TanStack Query holds server state. Template: `react-native-mvvm`.
- **Flutter:** one codebase for iOS and Android (+ web/desktop). Riverpod Notifiers (or Bloc) act as ViewModels. Template: `flutter-mvvm`.
- **React (web):** custom hooks as ViewModels, same idea as React Native. No template yet.
- **Laravel (PHP):** fast to build full APIs and admin panels; huge ecosystem; cheap hosting.
- **Node.js (TypeScript):** same language as the web frontend, good for I/O-heavy and real-time APIs.

## Data flow at a glance

```
MVC (iOS)     : View -> Controller -> Repository -> Controller -> View
MVVM          : View -> ViewModel  -> Repository -> ViewModel (state) -> View re-renders
Flutter MVVM  : Widget -> Notifier (ref) -> Repository -> state = ... -> Widget rebuilds (ref.watch)
RN MVVM       : Component -> useXViewModel -> Repository (via TanStack Query) -> { state } -> re-render
MVP           : View -> Presenter  -> Repository -> Presenter -> View interface -> View
Laravel       : Route -> FormRequest -> Controller -> Service -> Repository -> Model -> Resource (JSON) / Blade
Node layered  : Route -> validate -> Controller -> Service -> Repository -> DB -> Presenter (JSON)
```
