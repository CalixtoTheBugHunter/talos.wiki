---
    type: Architecture
    title: "Technology & Distribution"
    description: "Language, OS, architecture, sandboxing, distribution and update decisions for the Talos app."
    tags: [architecture, platform, release]
    timestamp: 2026-09-15
---
# Technology & Distribution

## Decisions

| Decision | Choice |
| --- | --- |
| Language / UI | Swift, SwiftUI with native Liquid Glass |
| Minimum OS | macOS 26 |
| Architecture | Apple Silicon only (arm64) |
| Sandboxing | **Unsandboxed** — required for spawning agent CLIs and free filesystem access |
| Distribution | Notarized DMG + Homebrew cask |
| Updates | Sparkle-style in-app auto-update, user-controlled |
| License | Apache-2.0 |
| Persistence | SQLite (local) + files in `.talos/` |
| Secrets | macOS Keychain only |
| Telemetry | **None.** No analytics, no phone-home, no crash upload without explicit opt-in |

---

## Explicitly rejected

### Mac App Store

App Sandbox blocks arbitrary subprocess execution and free filesystem access. Talos exists to
spawn agent CLIs and let them work across a project's files — sandboxing would break the core
concept. The built-in [session console](Session-Console) and every agent adapter depend on this.

### Cross-platform frameworks (Tauri, Electron)

Real Liquid Glass requires native AppKit/SwiftUI — it cannot be reproduced in a web view. The
memory footprint of a bundled browser runtime also violates the
[budgets](Vision-and-Principles#budgets-that-make-the-above-testable), which cap idle memory at
150 MB.

### Intel Macs, Rosetta, and universal binaries

**Talos does not support x86_64, and there is no fallback that makes it work anyway.** No universal
binary, no Rosetta path, no second slice kept building "in case". `Architecture | Apple Silicon only
(arm64)` above is the whole answer, and this section exists because that row states the target
without stating what happens to the alternative.

Talos is "an Apple Silicon–exclusive Mac app"
([Vision & Principles](Vision-and-Principles#talos-is-not-complicated)), and the exclusion is not a scheduling
decision that a later release reverses. The
[minimum OS](#decisions) is macOS 26, which no Intel Mac runs, so an x86_64 slice would target a
configuration that cannot install Talos at all.

**What is binding is the shipped artifact.** The notarized app bundle contains exactly one
architecture, and a universal or x86_64 bundle is a release defect. An x86_64 slice in an
*intermediate* build product — an object file, a synthesized package target, anything that never
reaches the bundle — is a **build-hygiene defect** rather than a broken SPEC promise: it wastes build
time and misreports the project's intent, and it is fixed on a ticket rather than blocking a release.
The distinction is not a loophole for shipping one. A bundle is checked with `lipo -archs` on the
binary inside it, and that check is the one that gates a release.

All three rejections trace back to constraints in [Vision & Principles](Vision-and-Principles).

#### Xcode cannot express arm64-only for a local package target

A documented toolchain limitation, because it changes how the constraint above is enforced. Under
**Xcode 26.6 / Swift 6.3.3**, a Release build through `Talos.xcodeproj` compiles the `TalosCore`
package target for `x86_64` as well as `arm64`, and **no committed project configuration prevents it.**

The `TalosCore` target is synthesized from `Package.swift` through the project's
`XCLocalSwiftPackageReference`, so it never enters the project's build-settings graph —
`xcodebuild -showBuildSettings` reports only the `Talos` app target. Six mechanisms were tried, each
in a throwaway clone against a fresh derived-data path, and every one left `x86_64 arm64` on
`TalosCore.o`:

| Mechanism | Where it was set |
| --- | --- |
| `ONLY_ACTIVE_ARCH = YES` | pbxproj, Release config |
| `VALID_ARCHS = arm64` | pbxproj |
| `EXCLUDED_ARCHS[sdk=macosx*] = "x86_64 i386"` | pbxproj |
| `ARCHS_STANDARD = arm64` | pbxproj, both configs |
| All five keys together | `.xcconfig` base configuration on both project-level configs |
| `-target arm64-apple-macos26.0` | `Package.swift`, via the target's `swiftSettings` |

Two details worth recording, because they rule out the obvious diagnosis:

- **Debug is already `arm64` alone, and stays that way with `ONLY_ACTIVE_ARCH` removed entirely.** So
  the double compile is not a missing `ONLY_ACTIVE_ARCH` in Release — the synthesized target is not
  reading that setting from the project at all. It resolves
  `VALID_ARCHS = arm64 arm64e i386 x86_64` in both configurations.
- `swift build -c release` produces `arm64` alone. The limitation is specific to building the package
  **through the Xcode project**, not to SwiftPM.

**So the constraint is enforced at the invocation.** Only a command-line override reaches the
synthesized target, because it applies globally, which is why the build command in the repo's
`README.md` passes `ARCHS=arm64 ONLY_ACTIVE_ARCH=YES` and those arguments are required rather than
advisory. This does not soften anything above: the release gate is still `lipo -archs` on the binary
inside the bundle, and that measures `arm64` with or without the overrides.

---

## Why unsandboxed is safe here

Running unsandboxed puts the burden of restraint on Talos rather than on the OS. That burden is
met by the [Safeguards & Autonomy](Safeguards-and-Autonomy) layer: deny-by-default tiers, a gate
between agent intent and execution, and a class of actions that can never be allowlisted.

The tradeoff is deliberate. A sandboxed Talos would be safer and useless.

---

## No telemetry

Talos collects nothing about you and sends nothing anywhere. Session records and token counts stay
on your machine in local SQLite, and [memories are plain-text files](Essential-Tools#the-store-is-files-sqlite-is-only-an-index)
under `.talos/local/memories/` that you can read, edit, and delete without Talos.

The [Monitor Screen](Essential-Tools#monitor-screen) works entirely offline: it parses your
agent's own session logs and maps them against price tables shipped inside the app. There is no
network call involved in cost tracking.

### Reference
Apple Xcode 27 Release Notes: https://developer.apple.com/documentation/updates/xcode
Swift Documentation: https://developer.apple.com/documentation/swift
