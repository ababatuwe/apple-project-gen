# Build and CI

## xcodebuild with Tuist

After generating the project, build with xcodebuild:

```bash
# Generate first
tuist generate --no-open

# Build
xcodebuild build \
  -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  COMPILATION_CACHE_ENABLE_CACHING=YES \
  CLANG_ENABLE_COMPILE_CACHE=YES \
  SWIFT_ENABLE_EXPLICIT_MODULES=YES \
  SWIFT_USE_INTEGRATED_DRIVER=YES
```

### Caching Flags

| Flag | Purpose |
|------|---------|
| `COMPILATION_CACHE_ENABLE_CACHING=YES` | Enables Xcode's compilation cache |
| `CLANG_ENABLE_COMPILE_CACHE=YES` | Caches Clang compilations |
| `SWIFT_ENABLE_EXPLICIT_MODULES=YES` | Explicit module builds (faster incremental) |
| `SWIFT_USE_INTEGRATED_DRIVER=YES` | Uses integrated Swift driver |

## Disable Code Signing

For CI and agent builds, disable signing to avoid certificate issues:

```bash
xcodebuild build \
  -scheme MyApp \
  CODE_SIGN_IDENTITY="" \
  CODE_SIGNING_REQUIRED=NO \
  CODE_SIGNING_ALLOWED=NO
```

Or in `Project.swift` settings:

```swift
settings: .settings(
    base: [
        "CODE_SIGN_IDENTITY": "",
        "CODE_SIGNING_REQUIRED": "NO",
    ]
)
```

## Running Tests

```bash
xcodebuild test \
  -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -resultBundlePath TestResults.xcresult \
  CODE_SIGN_IDENTITY=""
```

## Tuist Native Build

Tuist also has built-in build/test commands:

```bash
# Build
tuist build -- -destination 'platform=iOS Simulator,name=iPhone 16'

# Test
tuist test -- -destination 'platform=iOS Simulator,name=iPhone 16'
```

## CI Pipeline (GitHub Actions)

```yaml
name: Build & Test
on:
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-15
    steps:
      - uses: actions/checkout@v4

      - name: Select Xcode
        run: sudo xcode-select -s /Applications/Xcode_16.app

      - name: Install Tuist
        run: brew install tuist

      - name: Install dependencies
        run: tuist install

      - name: Generate project
        run: tuist generate --no-open

      - name: Build
        run: |
          xcodebuild build \
            -scheme MyApp \
            -destination 'platform=iOS Simulator,name=iPhone 16' \
            CODE_SIGN_IDENTITY=""

      - name: Test
        run: |
          xcodebuild test \
            -scheme MyApp \
            -destination 'platform=iOS Simulator,name=iPhone 16' \
            CODE_SIGN_IDENTITY=""
```

## Fastlane Integration

```ruby
# Fastfile
default_platform(:ios)

platform :ios do
  before_all do
    sh "tuist install"
    sh "tuist generate --no-open"
  end

  lane :build do
    build_app(
      scheme: "MyApp",
      clean: true,
      export_method: "app-store"
    )
  end

  lane :test do
    run_tests(
      scheme: "MyApp",
      device: "iPhone 16",
      code_coverage: true
    )
  end
end
```

## Clean Commands

```bash
# Clean Tuist caches
tuist clean

# Clean Xcode derived data
rm -rf ~/Library/Developer/Xcode/DerivedData

# Full reset (nuclear option)
tuist clean && rm -rf .build && tuist install && tuist generate --no-open
```
