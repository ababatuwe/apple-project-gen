# Dependencies

Tuist supports 5 dependency types. Using the wrong one is the most common LLM mistake.

## Decision Matrix

| Dependency type | When to use | Declaration |
|-----------------|-------------|-------------|
| `.target(name:)` | Code defined as a target in the same `Project.swift` | Inline |
| `.package(product:)` | Local SPM package in `packages: [.local(...)]` | `packages:` array |
| `.external(name:)` | Remote SPM package in `Tuist.swift` | `Tuist.swift` |
| `.sdk(name:type:)` | Apple system framework | None |
| `.xcframework(path:)` | Pre-built binary | File on disk |

## 1. Internal Target (`.target`)

For code declared as another `.target(...)` in the same `Project.swift`:

```swift
// In targets array:
.target(name: "SharedKit", ...),
.target(name: "PetFeature", ..., dependencies: [
    .target(name: "SharedKit"),  // same Project.swift
]),
.target(name: "MyApp", ..., dependencies: [
    .target(name: "SharedKit"),
    .target(name: "PetFeature"),
]),
```

## 2. Local SPM Package (`.package`)

For Swift packages that live in your repo as directories with their own `Package.swift`:

```swift
// Step 1: Declare in project packages
let project = Project(
    packages: [
        .local(path: "Packages/CPCore"),
        .local(path: "Packages/CPDesignSystem"),
    ],
    targets: [
        .target(name: "MyApp", ..., dependencies: [
            // Step 2: Reference by product name
            .package(product: "CPCore"),
            .package(product: "CPDesignSystem"),
        ]),
    ]
)
```

Each local package directory must contain a valid `Package.swift`.

### When to use `.target` vs `.package`

- **`.target`**: Code declared directly in `Project.swift` targets array. Source files are managed by Tuist.
- **`.package`**: Code in a separate directory with its own `Package.swift`. The package manages its own sources.

## 3. External/Remote Package (`.external`)

For third-party packages fetched from the internet:

```swift
// In Tuist.swift:
let tuist = Tuist(
    dependencies: .dependencies(
        swiftPackageManager: .init([
            .remote(
                url: "https://github.com/onevcat/Kingfisher",
                requirement: .upToNextMajor(from: "8.0.0")
            ),
        ])
    )
)

// In Project.swift targets:
.target(name: "MyApp", ..., dependencies: [
    .external(name: "Kingfisher"),
])
```

**Critical**: Run `tuist install` after changing `Tuist.swift` to fetch packages.

## 4. Apple SDK (`.sdk`)

For system frameworks:

```swift
dependencies: [
    .sdk(name: "HealthKit", type: .framework),
    .sdk(name: "WidgetKit", type: .framework),
    .sdk(name: "StoreKit", type: .framework),
]
```

## 5. XCFramework (`.xcframework`)

For pre-built binaries:

```swift
dependencies: [
    .xcframework(path: "Frameworks/Analytics.xcframework"),
]
```

## Static vs Dynamic Linking

| Product type | Linking | Best for |
|-------------|---------|----------|
| `.framework` | Dynamic | Feature modules (hot-reload in debug) |
| `.staticFramework` | Static | Shared utilities (faster app launch) |
| `.staticLibrary` | Static | C/ObjC code |

For most modular apps, use `.framework` for feature modules and `.staticFramework` for shared kits that rarely change.

## Conditional Dependencies

Use `#if` in manifest code for platform-conditional deps:

```swift
var deps: [TargetDependency] = [
    .target(name: "SharedKit"),
]
#if os(iOS)
deps.append(.sdk(name: "HealthKit", type: .framework))
#endif
```

## Common Mistakes

1. Using `.package(product:)` without declaring the package in `packages: []` — build error.
2. Using `.target(name:)` for a local SPM package — Tuist can't find it because it's not a manifest target.
3. Using `.external(name:)` without running `tuist install` — unresolved dependency.
4. Forgetting that `.external` packages are declared in `Tuist.swift`, not `Project.swift`.
