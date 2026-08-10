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

---

## Why unsandboxed is safe here

Running unsandboxed puts the burden of restraint on Talos rather than on the OS. That burden is
met by the [Safeguards & Autonomy](Safeguards-and-Autonomy) layer: deny-by-default tiers, a gate
between agent intent and execution, and a class of actions that can never be allowlisted.

The tradeoff is deliberate. A sandboxed Talos would be safer and useless.

---

## No telemetry

Talos collects nothing about you and sends nothing anywhere. All session records, token counts,
and memories stay on your machine in local SQLite and in `.talos/`.

The [Monitor Screen](Essential-Tools#monitor-screen) works entirely offline: it parses your
agent's own session logs and maps them against price tables shipped inside the app. There is no
network call involved in cost tracking.
