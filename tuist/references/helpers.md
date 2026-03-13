# ProjectDescriptionHelpers

Shared Swift code available to all Tuist manifests. Lives in `Tuist/ProjectDescriptionHelpers/`.

## Setup

Create the helpers directory:
```
Tuist/
  ProjectDescriptionHelpers/
    Constants.swift
    TargetFactory.swift
```

Import in any manifest:
```swift
import ProjectDescription
import ProjectDescriptionHelpers
```

## Shared Constants

```swift
// Tuist/ProjectDescriptionHelpers/Constants.swift
import ProjectDescription

public enum Constants {
    public static let organizationName = "com.example"
    public static let deploymentTarget: DeploymentTargets = .iOS("18.0")
    public static let swiftVersion = "6.0"

    public static let baseSettings: SettingsDictionary = [
        "SWIFT_VERSION": .string(swiftVersion),
        "SWIFT_STRICT_CONCURRENCY": "complete",
    ]

    public static let ciSettings: SettingsDictionary = [
        "CODE_SIGN_IDENTITY": "",
        "CODE_SIGNING_REQUIRED": "NO",
    ]
}
```

## Target Factory

Reduce boilerplate by creating factory functions:

```swift
// Tuist/ProjectDescriptionHelpers/TargetFactory.swift
import ProjectDescription

public extension Target {
    /// Create a feature framework target
    static func feature(
        name: String,
        destinations: Destinations = [.iPhone],
        dependencies: [TargetDependency] = [],
        resources: ResourceFileElements? = nil
    ) -> Target {
        .target(
            name: name,
            destinations: destinations,
            product: .framework,
            bundleId: "\(Constants.organizationName).features.\(name.lowercased())",
            deploymentTargets: Constants.deploymentTarget,
            sources: ["Packages/Features/\(name)/Sources/**"],
            resources: resources,
            dependencies: dependencies,
            settings: .settings(base: Constants.baseSettings)
        )
    }

    /// Create a unit test target for a feature
    static func featureTests(
        name: String,
        dependencies: [TargetDependency] = []
    ) -> Target {
        .target(
            name: "\(name)Tests",
            destinations: [.iPhone],
            product: .unitTests,
            bundleId: "\(Constants.organizationName).features.\(name.lowercased()).tests",
            deploymentTargets: Constants.deploymentTarget,
            sources: ["Packages/Features/\(name)/Tests/**"],
            dependencies: [.target(name: name)] + dependencies
        )
    }
}
```

Usage in `Project.swift`:

```swift
import ProjectDescription
import ProjectDescriptionHelpers

let project = Project(
    name: "MyApp",
    targets: [
        .feature(name: "PetFeature", dependencies: [.target(name: "SharedKit")]),
        .featureTests(name: "PetFeature"),
        .feature(name: "ShopFeature", dependencies: [.target(name: "SharedKit")]),
        .featureTests(name: "ShopFeature"),
    ]
)
```

## Shared Settings

```swift
// Tuist/ProjectDescriptionHelpers/Settings+Extensions.swift
import ProjectDescription

public extension Settings {
    static var app: Settings {
        .settings(
            base: Constants.baseSettings.merging([
                "CODE_SIGN_STYLE": "Automatic",
                "DEVELOPMENT_TEAM": "$(DEVELOPMENT_TEAM)",
            ]),
            configurations: [
                .debug(name: "Debug"),
                .release(name: "Release"),
            ]
        )
    }

    static var framework: Settings {
        .settings(base: Constants.baseSettings)
    }
}
```

## Scheme Factory

```swift
// Tuist/ProjectDescriptionHelpers/Scheme+Extensions.swift
import ProjectDescription

public extension Scheme {
    static func appScheme(
        name: String,
        testTargets: [String] = []
    ) -> Scheme {
        .scheme(
            name: name,
            shared: true,
            buildAction: .buildAction(targets: [.target(name)]),
            testAction: .targets(
                testTargets.map { .testableTarget(target: .target($0)) }
            ),
            runAction: .runAction(configuration: "Debug", executable: .target(name))
        )
    }
}
```

## When to Use Helpers

| Scenario | Use helpers? |
|----------|-------------|
| 2-3 targets, single project | No — inline is clearer |
| 5+ feature modules with same pattern | Yes — factory functions |
| Multiple `Project.swift` files in workspace | Yes — shared constants |
| CI vs local build settings | Yes — settings presets |

Helpers add a layer of indirection. Only use them when the boilerplate reduction justifies the abstraction.
