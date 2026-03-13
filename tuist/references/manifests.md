# Tuist Manifests

Tuist uses three manifest files written in Swift. Edit them with `tuist edit`.

## Project.swift

The primary manifest. Declares the project name, settings, targets, and schemes.

```swift
import ProjectDescription

let project = Project(
    name: "MyApp",
    organizationName: "com.example",
    options: .options(
        defaultKnownRegions: ["en"],
        developmentRegion: "en"
    ),
    packages: [
        // Local SPM packages (used with .package(product:) dependency)
        .local(path: "Packages/CoreKit"),
        .local(path: "Packages/DesignSystem"),
    ],
    settings: .settings(
        base: [
            "DEVELOPMENT_TEAM": "",
            "CODE_SIGN_STYLE": "Automatic",
        ],
        configurations: [
            .debug(name: "Debug"),
            .release(name: "Release"),
        ]
    ),
    targets: [
        // ... target declarations
    ],
    schemes: [
        // ... scheme declarations
    ]
)
```

### Key fields

| Field | Purpose |
|-------|---------|
| `name` | Project name, used for `.xcodeproj` filename |
| `organizationName` | Bundle ID prefix (e.g., `"com.example"`) |
| `options` | Localization regions, text settings |
| `packages` | Local or remote SPM packages available to targets |
| `settings` | Project-level build settings and configurations |
| `targets` | Array of `.target(...)` declarations |
| `schemes` | Build/test/run scheme definitions |

## Workspace.swift

Optional. Only needed when combining multiple `Project.swift` files into one workspace.

```swift
import ProjectDescription

let workspace = Workspace(
    name: "MyWorkspace",
    projects: [
        "Apps/iOS",
        "Apps/watchOS",
        "Packages/**",
    ]
)
```

## Tuist.swift (Package.swift bridge)

Declares external (remote) SPM dependencies. These are resolved via `tuist install`.

```swift
import ProjectDescription

let tuist = Tuist(
    project: .tuist(
        compatibleXcodeVersions: .all,
        swiftVersion: "6.0"
    ),
    dependencies: .dependencies(
        swiftPackageManager: .init([
            .remote(url: "https://github.com/firebase/firebase-ios-sdk", requirement: .upToNextMajor(from: "11.0.0")),
            .remote(url: "https://github.com/onevcat/Kingfisher", requirement: .upToNextMajor(from: "8.0.0")),
        ])
    )
)
```

After editing `Tuist.swift`, always run:
```bash
tuist install    # Resolves and fetches packages
tuist generate   # Regenerates Xcode project
```

## Schemes

Schemes control what gets built, tested, and run:

```swift
.scheme(
    name: "MyApp",
    shared: true,
    buildAction: .buildAction(targets: ["MyApp"]),
    testAction: .targets([
        .testableTarget(target: .target("CoreKitTests")),
        .testableTarget(target: .target("FeatureTests")),
    ]),
    runAction: .runAction(configuration: "Debug", executable: "MyApp")
)
```

- Always set `shared: true` so the scheme is checked into version control.
- The `testAction` can aggregate tests from multiple targets.
- Use a separate scheme for watchOS targets (they can't share a scheme with iOS).
