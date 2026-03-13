# Targets

A target is a single build product: an app, framework, test bundle, or extension.

## Full Target API

```swift
.target(
    name: "MyApp",
    destinations: [.iPhone],           // or [.iPhone, .appleWatch], [.iPad, .mac]
    product: .app,                     // .framework, .unitTests, .appExtension, .staticLibrary
    bundleId: "com.example.app",
    deploymentTargets: .iOS("18.0"),   // or .multiplatform(iOS: "18.0", watchOS: "11.0")
    infoPlist: .extendingDefault(with: [...]),
    sources: ["Sources/**"],
    resources: ["Resources/**"],
    buildableFolders: ["Sources/", "Resources/"],
    entitlements: .dictionary([...]),
    dependencies: [...],
    settings: .settings(base: [...])
)
```

## Products

| Product | Use case |
|---------|----------|
| `.app` | Main application target |
| `.framework` | Shared code module (dynamic) |
| `.staticFramework` | Shared code module (static, faster launch) |
| `.unitTests` | Test bundle |
| `.appExtension` | Widget, notification, share extension |
| `.appClip` | App Clip target |

## Destinations

```swift
// Single platform
destinations: [.iPhone]
destinations: [.iPad]
destinations: [.appleWatch]
destinations: [.mac]

// Multi-platform (framework shared across platforms)
destinations: [.iPhone, .appleWatch]
destinations: [.iPhone, .iPad, .mac]
```

## Deployment Targets

```swift
// Single platform
deploymentTargets: .iOS("18.0")
deploymentTargets: .watchOS("11.0")
deploymentTargets: .macOS("15.0")

// Multi-platform (used with multi-destination frameworks)
deploymentTargets: .multiplatform(iOS: "18.0", watchOS: "11.0")
```

## Info.plist

Use `.extendingDefault(with:)` to add keys on top of Tuist's auto-generated plist:

```swift
infoPlist: .extendingDefault(with: [
    "CFBundleDisplayName": "My App",
    "UILaunchScreen": [:],
    "NSHealthShareUsageDescription": "We use your health data to track progress.",
    "CFBundleURLTypes": .array([
        .dictionary([
            "CFBundleURLSchemes": .array([.string("myapp")]),
            "CFBundleURLName": .string("com.example.app"),
        ]),
    ]),
])
```

### Common plist keys

| Key | Purpose |
|-----|---------|
| `UILaunchScreen` | Launch screen config (use `[:]` for default) |
| `CFBundleDisplayName` | App name under icon |
| `NSHealthShareUsageDescription` | HealthKit permission string |
| `WKApplication` | `true` for watchOS apps |
| `WKCompanionAppBundleIdentifier` | Links watchOS app to iOS companion |
| `NSExtension` | Extension point config (widgets, etc.) |

## Entitlements

Declare entitlements inline — no separate `.entitlements` file needed:

```swift
entitlements: .dictionary([
    "com.apple.security.application-groups": .array([
        .string("group.com.example.shared"),
    ]),
    "com.apple.developer.healthkit": .boolean(true),
    "com.apple.developer.healthkit.access": .array([]),
    "com.apple.developer.healthkit.background-delivery": .boolean(true),
])
```

## Multi-Platform Targets

Shared frameworks that compile for both iOS and watchOS:

```swift
// Shared kit — compiles for both platforms
.target(
    name: "SharedKit",
    destinations: [.iPhone, .appleWatch],
    product: .framework,
    bundleId: "com.example.kit",
    deploymentTargets: .multiplatform(iOS: "18.0", watchOS: "11.0"),
    sources: ["Packages/SharedKit/Sources/**"],
    dependencies: []
)
```

Use `#if os(iOS)` / `#if os(watchOS)` in source files for platform-specific code.

## Widget / Extension Targets

```swift
.target(
    name: "MyWidgetExtension",
    destinations: [.appleWatch],  // or [.iPhone]
    product: .appExtension,
    bundleId: "com.example.app.watch.widget",
    deploymentTargets: .watchOS("11.0"),
    infoPlist: .extendingDefault(with: [
        "NSExtension": [
            "NSExtensionPointIdentifier": "com.apple.widgetkit-extension",
        ],
    ]),
    sources: ["Apps/WidgetExtension/Sources/**"],
    entitlements: .dictionary([
        "com.apple.security.application-groups": .array([
            .string("group.com.example.shared"),
        ]),
    ]),
    dependencies: [
        .target(name: "SharedKit"),
    ]
)
```

## Build Settings

```swift
settings: .settings(
    base: [
        "SWIFT_VERSION": "6.0",
        "SWIFT_STRICT_CONCURRENCY": "complete",
        "CODE_SIGN_STYLE": "Automatic",
        "DEVELOPMENT_TEAM": "$(DEVELOPMENT_TEAM)",
    ],
    configurations: [
        .debug(name: "Debug"),
        .release(name: "Release"),
    ]
)
```

For CI/agent builds, override signing:
```swift
"CODE_SIGN_IDENTITY": "",
"CODE_SIGNING_REQUIRED": "NO",
```
