<p align="center">
  <img src="assets/logo.svg" alt="Tuist Agent Skill" width="400">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/Tuist-4+-6236FF.svg" alt="Tuist 4+">
  <img src="https://img.shields.io/badge/Swift-6.0+-F05138.svg" alt="Swift 6.0+">
</p>

# Tuist Agent Skill

Helps AI coding assistants generate correct, modular Tuist projects — covering manifest structure, target declaration, dependency wiring, and CI builds. Based on real patterns from production multi-platform iOS/watchOS apps.

## Installation

```bash
npx skills add https://github.com/ababatuwe/apple-project-gen --skill tuist
```

## Usage

- **Claude Code**: `/tuist`
- **Codex / OpenAI**: `$tuist`
- **Cursor / Gemini**: Automatically triggered when working with Tuist files

## What's Covered

- **Manifests** — `Project.swift`, `Workspace.swift`, `Tuist.swift` structure and editing
- **Targets** — Products, destinations, deployment targets, Info.plist, entitlements, multi-platform
- **Dependencies** — All 5 types: `.target`, `.package`, `.external`, `.sdk`, `.xcframework`
- **Modular architecture** — Feature module patterns, shared kit, dependency rules
- **Build & CI** — xcodebuild flags, caching, code signing, GitHub Actions, Fastlane
- **Resources** — Asset catalogs, string catalogs, bundle accessors, custom fonts
- **Helpers** — `ProjectDescriptionHelpers` factories, shared constants, settings presets

## Why This Exists

LLMs consistently make the same Tuist mistakes:

1. Forgetting `tuist install` before `tuist generate`
2. Confusing `.target(name:)` with `.package(product:)` dependency types
3. Launching Xcode in CI (missing `--no-open`)
4. Leaving code signing enabled in agent builds
5. Using wrong deployment target APIs for multi-platform targets

This skill prevents all of them.

## Contributing

Contributions are welcome! Focus on:

- Edge cases and gotchas that trip up AI agents
- Real-world patterns from production Tuist projects
- Corrections to outdated API usage

Please keep reference files focused and under 200 lines each.

## Credits

Built by [Kebzi Studio](https://github.com/ababatuwe) from patterns in production iOS/watchOS apps.

## License

MIT — see [LICENSE](LICENSE) for details.
