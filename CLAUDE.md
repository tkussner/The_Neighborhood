# CLAUDE.md — The Neighborhood

This file provides context and conventions for AI assistants (Claude Code and others) working in this repository.

---

## Project Overview

**The Neighborhood** is a native iOS application built with Swift and SwiftUI. It targets iOS 16+ and is developed in Xcode.

---

## Repository Structure

```
The_Neighborhood/
├── The_Neighborhood/           # Main app target
│   ├── App/                    # App entry point (@main), AppDelegate if needed
│   ├── Features/               # Feature modules (one folder per feature)
│   │   └── <FeatureName>/
│   │       ├── Views/          # SwiftUI views for this feature
│   │       ├── ViewModels/     # ObservableObject / @Observable view models
│   │       └── Models/         # Feature-specific data models
│   ├── Core/                   # Shared business logic
│   │   ├── Models/             # Shared data models
│   │   ├── Services/           # Networking, persistence, location, etc.
│   │   └── Extensions/         # Swift/SwiftUI extensions
│   ├── UI/                     # Shared UI components and design system
│   │   ├── Components/         # Reusable SwiftUI views
│   │   └── Styles/             # ViewModifiers, ButtonStyles, etc.
│   └── Resources/              # Assets.xcassets, Info.plist, fonts, etc.
├── The_NeighborhoodTests/      # Unit tests (XCTest)
├── The_NeighborhoodUITests/    # UI tests (XCUITest)
└── CLAUDE.md
```

> As the project grows, update this section to reflect the actual directory structure.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Language | Swift 5.9+ |
| UI Framework | SwiftUI |
| Minimum Deployment | iOS 16.0 |
| Architecture | MVVM |
| Async | Swift Concurrency (async/await, actors) |
| Testing | XCTest, XCUITest |
| Dependency Management | Swift Package Manager (SPM) |

---

## Architecture Conventions

### MVVM

- **Views** are SwiftUI structs. They hold no business logic — only layout and bindings.
- **ViewModels** are `@Observable` classes (iOS 17+) or `ObservableObject` classes. They own state, perform async work, and call services.
- **Models** are plain Swift value types (`struct`) unless identity semantics require a class.
- **Services** are injected via the SwiftUI environment or direct initialization. Avoid singletons except where truly global (e.g., a shared analytics client).

### Dependency Injection

Prefer passing dependencies explicitly through initializers or via `.environment()`. Avoid reaching into a global `shared` instance inside a view or view model.

### Navigation

Use `NavigationStack` with a centralized navigation path (`NavigationPath` or a typed enum) managed by a coordinator or the top-level view model. Avoid deeply nested `NavigationLink(destination:)` calls.

---

## Code Conventions

### Swift Style

- Follow [Swift API Design Guidelines](https://swift.org/documentation/api-design-guidelines/).
- 4-space indentation, no tabs.
- Line length: aim for ≤120 characters.
- Use `let` over `var` wherever possible.
- Prefer value types (`struct`, `enum`) over reference types (`class`).
- Mark `final` on classes that are not designed for subclassing.

### Naming

- Types: `UpperCamelCase` — `UserProfileView`, `AuthService`
- Properties/functions: `lowerCamelCase` — `isLoading`, `fetchNeighborhood()`
- Constants: `lowerCamelCase` at site of use; top-level `enum` namespaces for grouped constants (`enum AppConstants`)
- Protocol names: use nouns (`Repository`) or adjective suffixes (`Cacheable`, `Identifiable`)

### SwiftUI Specifics

- Extract subviews aggressively to keep `body` readable (≤50 lines is a good target).
- Use `@ViewBuilder` helper functions or private computed properties to break up complex layouts.
- Prefer `task {}` modifier over `.onAppear` for async work.
- Do not put business logic inside `body`.

### Error Handling

- Use Swift's typed `throws` / `try` / `catch` for recoverable errors.
- Surface errors to the user via a view model property (e.g., `var errorMessage: String?`), not via `fatalError`.
- Reserve `fatalError` and `preconditionFailure` for programmer errors (broken invariants), not runtime failures.

### Concurrency

- Annotate all `ObservableObject` / `@Observable` view models with `@MainActor`.
- Use `async/await` for all asynchronous work; avoid completion handler callbacks.
- Isolate shared mutable state behind an `actor` when accessed from multiple tasks.

---

## Testing

### Unit Tests (`The_NeighborhoodTests/`)

- One test file per production type, named `<TypeName>Tests.swift`.
- Use XCTest. Mirror the production source structure inside the test target.
- Mock service dependencies with protocols + test doubles; do not hit the network or disk in unit tests.
- Aim for coverage of view model logic, service transformations, and model helpers.

### UI Tests (`The_NeighborhoodUITests/`)

- Test critical user flows (onboarding, core feature paths) rather than exhaustive UI coverage.
- Use accessibility identifiers (`.accessibilityIdentifier("...")`) to locate elements; do not rely on UI labels that change.

### Running Tests

```bash
# From the command line (requires Xcode and a simulator)
xcodebuild test \
  -scheme The_Neighborhood \
  -destination 'platform=iOS Simulator,name=iPhone 16,OS=latest' \
  -resultBundlePath TestResults.xcresult
```

Or run tests from within Xcode with **Cmd+U**.

---

## Build & Development Workflow

### Prerequisites

- Xcode 15+ (latest stable recommended)
- Swift 5.9+
- iOS 16+ simulator or physical device

### Opening the Project

```bash
open The_Neighborhood.xcodeproj
# or if using an Xcode workspace (e.g., with CocoaPods):
open The_Neighborhood.xcworkspace
```

### Scheme Conventions

| Scheme | Purpose |
|---|---|
| `The_Neighborhood` | Development build |
| `The_Neighborhood-Staging` | Staging/QA build (if configured) |
| `The_Neighborhood-Release` | App Store release build |

### Adding Dependencies

Use **Swift Package Manager** exclusively. Add packages via Xcode → File → Add Package Dependencies. Do not introduce CocoaPods or Carthage without team discussion.

---

## Git Conventions

### Branches

- `main` — stable, deployable code
- `develop` — integration branch (if used)
- `feature/<short-description>` — new features
- `fix/<short-description>` — bug fixes
- `claude/<description>` — AI-generated branches

### Commit Messages

Use the imperative mood, present tense:
```
Add neighborhood feed view model
Fix crash when location permission is denied
Refactor AuthService to use async/await
```

Keep the subject line under 72 characters. Add a body for non-obvious changes.

### Pull Requests

- All changes go through a PR; no direct pushes to `main`.
- Include a brief description of what changed and why.
- Ensure tests pass before requesting review.

---

## Common Tasks for AI Assistants

### Adding a New Feature

1. Create a folder under `The_Neighborhood/Features/<FeatureName>/`.
2. Add `Views/`, `ViewModels/`, and `Models/` subfolders as needed.
3. Create the view model first, then the view — keep logic out of the view.
4. Register any new services in the app's dependency setup.
5. Add unit tests for the view model in `The_NeighborhoodTests/`.

### Modifying Existing Code

- Read the file before editing.
- Preserve existing code style (indentation, naming) in the file you edit.
- Do not refactor unrelated code in the same PR/commit.

### What to Avoid

- Do not add `print()` statements to production code; use `Logger` from `OSLog`.
- Do not force-unwrap (`!`) optionals in production paths; use `guard let` or `if let`.
- Do not introduce new third-party dependencies without discussion.
- Do not store secrets (API keys, tokens) in source files; use `.xcconfig` files or the Keychain.

---

## Environment & Secrets

- Environment-specific configuration (API base URLs, feature flags) belongs in `.xcconfig` files, not hardcoded in Swift.
- Sensitive credentials (tokens, private keys) must be stored in the iOS Keychain at runtime; never committed to the repo.
- A `.env` or `Secrets.xcconfig` file (gitignored) may be used locally for development keys.

---

## Notes for This Session

- This repository was initialized empty. The structure above is the intended target layout — create directories as features are built.
- Update this file whenever the actual structure diverges from the documented structure.
