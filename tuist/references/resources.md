# Resources

How Tuist handles assets, string catalogs, and bundle accessors.

## Resource Globs

Declare resources in targets using glob patterns:

```swift
// All resources in a directory
resources: ["Resources/**"]

// Specific files
resources: [
    "Resources/Assets.xcassets",
    "Resources/Localizable.xcstrings",
]

// Multiple directories
resources: [
    "Resources/**",
    "Sources/**/*.json",
]
```

## Asset Catalogs (.xcassets)

Place asset catalogs in your resources directory:

```
Resources/
  Assets.xcassets/
    Colors/
      Primary.colorset/
    Images/
      AppIcon.appiconset/
```

Reference in target:
```swift
resources: ["Resources/Assets.xcassets"]
```

## String Catalogs (.xcstrings)

Xcode 15+ string catalogs for localization:

```swift
resources: ["Resources/Localizable.xcstrings"]
```

Enable localization in project options:
```swift
options: .options(
    defaultKnownRegions: ["en", "sw", "lg"],
    developmentRegion: "en"
)
```

## Bundle Accessors

Tuist auto-generates `Bundle.module` for SPM packages. For Tuist targets, access resources through the target's bundle:

```swift
// In a Tuist target
Image("logo", bundle: .main)
Color("primary", bundle: .main)

// In a local SPM package
Image("logo", bundle: .module)
Text("welcome_message", bundle: .module)
```

## Resource Synthesis

Tuist can generate type-safe resource accessors. Configure in `Tuist.swift`:

```swift
let tuist = Tuist(
    project: .tuist(
        resourceSynthesizers: [
            .assets(),        // SwiftGen-style asset accessors
            .strings(),       // Typed string accessors
            .fonts(),         // Font accessors
        ]
    )
)
```

This generates code like:
```swift
// Instead of: Image("AppIcon")
// Use: Asset.appIcon.image
```

## Shared Resources Across Targets

If multiple targets need the same resources, put them in a shared framework:

```swift
.target(
    name: "DesignSystem",
    product: .framework,
    resources: [
        "Packages/DesignSystem/Resources/Colors.xcassets",
        "Packages/DesignSystem/Resources/Fonts/**",
    ],
    ...
)
```

Then access from any target that depends on it:
```swift
// In DesignSystem package
public enum DSFonts {
    public static func poppins(_ size: CGFloat) -> Font {
        .custom("Poppins-Regular", size: size, relativeTo: .body)
    }
}
```

## Custom Fonts

1. Add font files to resources:
```swift
resources: ["Resources/Fonts/**"]
```

2. Register in Info.plist:
```swift
infoPlist: .extendingDefault(with: [
    "UIAppFonts": .array([
        .string("Poppins-Regular.ttf"),
        .string("Poppins-Bold.ttf"),
    ]),
])
```
