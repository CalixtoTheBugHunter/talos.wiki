---
    type: Design Foundation
    title: "Foundations: Accessibility"
    description: "The mechanism behind each accessibility release-gate requirement: what the platform provides, what Talos builds, and how each is proven."
    tags: [design, accessibility, release]
    timestamp: 2026-08-11
---
# Foundations: Accessibility

Accessibility is the foundation that decides how Talos meets its release gate: which parts the
platform provides, which parts Talos must build, and how each one is proven before release.

[The accessibility gate](Essential-Tools#accessibility) is the authority — "Accessibility is a
**release gate, not a backlog item.**" — and it owns the list of six requirements. This page never
restates that list; it names the mechanism behind each one, because an outcome with no mechanism is
an outcome that gets argued about at review time. Where the two pages appear to disagree, the gate
wins.

---

## Most of the gate is inherited

Talos "defines no design language of its own" and adopts the platform's
([the platform is the design system](Design-System#the-platform-is-the-design-system)),
which settles most of this gate before a line of Talos code runs. Dark and Light mode, and contrast
meeting "**WCAG 2.2 AA** in both modes", arrive with Apple's semantic colors. Talos meets them by
using those colors and by never introducing a value the system does not vouch for.

A hex literal in a Talos view is therefore a defect, not a shortcut: it is a contrast promise — two
appearance modes, two contrast settings, every text size — that nobody is maintaining. Apple keeps
that promise for the semantic colors across OS releases. A hand-picked value stops being checked
the day it is committed.

---

## Text size

macOS does not support Dynamic Type. That is Apple's own stated position rather than a gap in
Talos: iOS scales app text from a system setting, macOS offers no equivalent. So "Text-size
editing" is the one gate bullet no adoption rule can satisfy, and Talos ships the mechanism itself.

### The control Talos owns

- Surfaced in the **View menu**, and bound to `⌘+`, `⌘-`, and `⌘0`.
- A **range of 100%–200% in six steps**.
- **Persisted across launches**, so the setting survives quit, relaunch, and update.
- **No fixed point sizes anywhere** — every text style is a semantic macOS text style scaled by the
  current factor.
- **Every surface holds its layout at 200%**: no clipping, no truncation that removes meaning, no
  overlap. A layout that works only at 100% is a defect, as a Light-mode-only view is.

Verification is mechanical: the `a11y` stage is an XCUITest stage and a required check
([CI pipeline order](Engineering-Standards#ci-pipeline-order)), and it exercises every surface at
100% and at 200%, in both appearance modes.

### Why Talos owns this rather than following a setting

macOS does expose an app-text-size setting, and it does not reach all app text. A gate resting on
it could not be demonstrated — a reviewer would change the system value, watch part of the window
respond, and have nothing to point at for the rest. These gates exist, per
[DoD](MVP-Definition-of-Done#notes-on-the-harder-criteria), "so that 'lightweight' and 'accessible'
are not opinions at review time". A gate nobody can demonstrate is an opinion.

---

## VoiceOver

The gate requires "Full **VoiceOver** labeling". *Full* carries weight in an app whose main surface
is streaming output from someone else's agent, so this is what it means here.

- **Every control has a label**, and a hint wherever its effect is not obvious from the label.
- **Streaming agent output is announced without flooding** — one announcement per meaningful unit
  of output, never one per token.
- **The approval prompt is reachable and readable in full before it can be acted on.** A prompt
  that can be answered before it has been heard is the
  [deceptive design](Vision-and-Principles#talos-is-not-a-place-for-deceptive-design) case, not a
  labeling gap.
- **The actor is always identifiable** — a VoiceOver user tells Talos's own words from the agent's
  words at every point, which is the audible half of the rule that
  [Talos never says "I"](Foundations-Content-and-Voice#talos-never-says-i).
- **Every element's role is real.** Nothing is marked decorative to avoid having to describe it.

---

## Reduce Transparency and Reduce Motion

The gate honors both settings and states the visual consequence: Liquid Glass "degrades to solid
surfaces". It adds its own emphasis — Liquid Glass is "the visual identity of Talos, and it must
still be fully usable with that identity switched off".

Talos never reaches for a glass effect by hand — glass is
[inherited, never applied](Design-System#liquid-glass-is-inherited-never-applied) — so
the degradation is the system's work, and Talos's obligation is narrower and testable.

> **No information in Talos is carried by the material, by motion, or by color alone.**

If a surface's meaning depends on translucency, on layering, or on where a glass boundary falls,
that meaning is unavailable to a Reduce Transparency user and the surface is wrong. The material is
decoration the system may remove at any moment; anything load-bearing survives its removal. Reduce
Motion has the same shape — no state change is communicated only by an animation, because a spinner
that is the only sign work is running says nothing once the motion is gone.

---

## Never by color alone

The third case is not a system setting at all. **Approval and denial, success and failure, and tier
are never distinguished by color alone** — each carries a text label or an SF Symbol as well.

This is "Talos never induces users into errors"
([no deceptive design](Vision-and-Principles#talos-is-not-a-place-for-deceptive-design)) applied to
the one screen where a misread costs the most, and it is the reasoning
[Safeguards](Safeguards-and-Autonomy#rules) already gives for banning pre-checked destructive
defaults. A red tint is the whole warning for some users and no warning at all for others, and the
action behind it is the one that cannot be undone.

---

## Keyboard

"Complete **keyboard navigation** with no mouse-only paths" is part of this gate, and the `a11y`
stage drives every surface without a pointer to prove it. The binding shortcut map, the focus
rules, and why Return never approves an irreversible action are decided in
[Foundations: Interaction & Keyboard](Foundations-Interaction-and-Keyboard).

---

## How the gate is checked

| Requirement | How it is verified |
| --- | --- |
| Dark/Light mode | `a11y` — every surface exercised in both appearance modes |
| Text-size editing | `a11y` — every surface at 100% and 200%, in both modes; `lint` rejects a fixed point size and `Font.custom` through the SwiftLint custom rules `talos_no_fixed_point_size` and `talos_no_font_custom`, per [decision 56](Decision-Log#engineering-decisions) |
| Full VoiceOver labeling | `a11y` — label, hint, and role asserted on every control, plus announcement behavior on streaming output and on the approval prompt |
| Complete keyboard navigation | `a11y` — every surface driven keyboard-only, with no pointer events |
| Reduce Motion and Reduce Transparency | `a11y` — every surface run with both settings on; review confirms no meaning is carried by material or motion |
| Contrast meeting WCAG 2.2 AA | Inherited from semantic colors; `lint` rejects a hex or literal color through the SwiftLint custom rule `talos_no_hex_or_literal_color` and `#colorLiteral` through the already-enabled `discouraged_object_literal`, and rejects a bundled color asset through `tools/design-guard/design-guard.sh`, which scans for `*.colorset` because an asset catalog is not a Swift file SwiftLint can see, plus `talos_no_named_color_asset` for the Swift-side lookup that resolves one — per [decision 56](Decision-Log#engineering-decisions) |
| Never by color alone | Review, against the list above — every state carries a label or a symbol |

Accessibility is not a phase at the end. `a11y` is a first-class commit scope and board area
([Conventional Commits](Engineering-Standards#conventional-commits)), so the work is planned,
reviewed, and released like any other work — and item 10 of the
[MVP Definition of Done](MVP-Definition-of-Done#checklist) requires that "every accessibility gate
is met" before v1.0 ships, which makes every row above a condition of release.
