# Modular Architecture

Organize large projects into feature modules with clear dependency rules.

## Dependency Rule

```
App → Features, SharedKit
Feature → SharedKit ONLY
Feature → Feature: NEVER
SharedKit → (no internal deps)
```

This rule prevents circular dependencies and enables parallel compilation.

## Two Approaches

### Approach 1: Tuist Targets (all in one Project.swift)

All modules are `.target(...)` entries in the same manifest. Best for smaller projects.

```swift
let project = Project(
    name: "StepPet",
    targets: [
        // App
        .target(name: "StepPet", ..., dependencies: [
            .target(name: "StepPetKit"),
            .target(name: "PetFeature"),
            .target(name: "ShopFeature"),
        ]),
        // Shared kit
        .target(name: "StepPetKit", ..., dependencies: []),
        // Features
        .target(name: "PetFeature", ..., dependencies: [
            .target(name: "StepPetKit"),
        ]),
        .target(name: "ShopFeature", ..., dependencies: [
            .target(name: "StepPetKit"),
        ]),
    ]
)
```

**Source layout:**
```
Packages/
  StepPetKit/Sources/
  Features/
    PetFeature/Sources/
    ShopFeature/Sources/
Apps/
  StepPet/Sources/
```

### Approach 2: Local SPM Packages (each module is a Package.swift)

Each module is a standalone SPM package. Best for larger projects where modules have their own tests and can be developed independently.

```swift
let project = Project(
    name: "CafePap",
    packages: [
        .local(path: "Packages/CPCore"),
        .local(path: "Packages/CPDomain"),
        .local(path: "Packages/CPDesignSystem"),
        .local(path: "Packages/CPMenuFeature"),
        .local(path: "Packages/CPOrderingFeature"),
    ],
    targets: [
        .target(name: "CafePap", ..., dependencies: [
            .package(product: "CPCore"),
            .package(product: "CPDomain"),
            .package(product: "CPDesignSystem"),
            .package(product: "CPMenuFeature"),
            .package(product: "CPOrderingFeature"),
        ]),
    ]
)
```

**Source layout:**
```
Packages/
  CPCore/
    Package.swift
    Sources/CPCore/
  CPDomain/
    Package.swift
    Sources/CPDomain/
  CPMenuFeature/
    Package.swift
    Sources/CPMenuFeature/
```

## Naming Conventions

| Layer | Prefix pattern | Example |
|-------|---------------|---------|
| App | `{AppName}` | `CafePap`, `StepPet` |
| Shared kit | `{AppName}Kit` or `{Prefix}Core` | `StepPetKit`, `CPCore` |
| Domain models | `{Prefix}Domain` | `CPDomain` |
| Design system | `{Prefix}DesignSystem` | `CPDesignSystem` |
| Feature | `{Name}Feature` | `PetFeature`, `CPMenuFeature` |
| Data/networking | `{Prefix}Data` | `CPData` |
| Architecture | `{Prefix}Architecture` | `CPArchitecture` |

## Module Types and Responsibilities

| Module | Contains | Depends on |
|--------|----------|------------|
| **App** | App entry point, navigation, DI wiring | All features + shared |
| **Feature** | Views, ViewModels, feature-specific logic | SharedKit/Domain only |
| **SharedKit/Core** | Models, extensions, utilities, constants | Nothing internal |
| **Domain** | Entities, protocols, repository interfaces | Core only |
| **Data** | API clients, persistence, repository impls | Domain, Core |
| **DesignSystem** | Reusable UI components, colors, fonts | Core only |

## Test Targets

Each module should have a corresponding test target:

```swift
// Feature
.target(name: "PetFeature", product: .framework, ...),
// Its tests
.target(
    name: "PetFeatureTests",
    destinations: [.iPhone],
    product: .unitTests,
    bundleId: "com.example.features.pet.tests",
    deploymentTargets: .iOS("18.0"),
    sources: ["Packages/Features/PetFeature/Tests/**"],
    dependencies: [
        .target(name: "PetFeature"),
    ]
)
```

## Multi-Platform Modules

Shared modules can target multiple platforms:

```swift
// Runs on both iOS and watchOS
.target(
    name: "StepPetKit",
    destinations: [.iPhone, .appleWatch],
    product: .framework,
    deploymentTargets: .multiplatform(iOS: "18.0", watchOS: "11.0"),
    ...
)

// iOS-only feature
.target(
    name: "ShopFeature",
    destinations: [.iPhone],
    product: .framework,
    deploymentTargets: .iOS("18.0"),
    ...
)
```

Only shared kit and platform-agnostic features should be multi-destination. Most features are iOS-only.
