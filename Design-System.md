---
    type: Design Foundation
    title: Design System
    description: "Overview of the five design foundations every Talos surface inherits, so no surface decides them twice."
    tags: [design, foundations]
    timestamp: 2026-08-10
---
# Design System

Foundations are the decisions every Talos surface inherits, so that no surface decides them twice.

A foundation is not a style guide and it is not advice. It is a **binding SPEC page** like every
other page in this wiki: a board item points at it through its `Spec Page` field, a PR quotes its
lines verbatim, and code that contradicts it is a bug.

---

## Why this section exists

[Conventional Commits](Engineering-Standards#conventional-commits) already makes `ui` and `a11y`
first-class scopes, and every board item "carries a **Spec Page** field and a **DoD** field" so
that "an item that implements nothing in the spec, or advances no criterion, is an item that needs
justifying before it is built" — see
[the spec-driven workflow](Engineering-Standards#spec-driven-workflow).

Until this section existed, a `ui`-scoped item had no page to point at. That gap has a predictable
ending: the first person to write a view decides the app's typography, and the second person
disagrees in review. Neither decision was ever a decision. This section closes the gap so that
`ui` and `a11y` work is spec-driven on the same terms as everything else.

---

## The platform is the design system

> **Talos defines no design language of its own. It adopts the platform's, completely.**

| Talos adopts | Talos never defines |
| --- | --- |
| System semantic colors — label, background, separator, control | A brand palette, a hex literal, a bundled color asset |
| The user's own accent color | An accent color of Talos's own |
| macOS text styles | A type scale, or a fixed point size |
| SF Symbols | A custom icon set |
| Standard system spacing metrics | A spacing grid, or hard-coded insets |
| Liquid Glass as SwiftUI applies it | A custom material, or a hand-placed glass effect |
| System animation defaults | A motion curve, duration table, or easing set |

A design language is a promise to hold contrast in two appearance modes, at two contrast settings,
at every text size, against a material that samples whatever is behind it. Apple maintains that
promise across OS releases. A second promise maintained here would be one more thing to keep in
sync and the first to fall behind — and it would move the
[accessibility gate](Essential-Tools#accessibility) off the system's shoulders and onto ours.

### Liquid Glass is inherited, never applied

Liquid Glass is "the visual identity of Talos"
([accessibility](Essential-Tools#accessibility)), and Talos gets it the way the platform hands it
out: standard SwiftUI components, window chrome, toolbars, sheets, sidebars, controls. Talos never
reaches for the effect by hand.

- **No** glass-effect modifier on a Talos view.
- **No** glass-effect container of Talos's own.
- **No** custom material, tint, or blur behind a Talos surface.

The budgets are why this is a rule rather than a preference. They require **120 fps on ProMotion
with no dropped frames** during Liquid Glass animation
([budgets](Vision-and-Principles#budgets-that-make-the-above-testable)), and hand-placed glass
containers layered on each other are the cheapest way to lose it. Inherited glass also degrades to
solid surfaces under Reduce Transparency without anyone writing that path — see
[Foundations: Accessibility](Foundations-Accessibility#reduce-transparency-and-reduce-motion).

---

## How a foundation binds

Foundations are [Root Talos Guidelines](Talos-Guidelines#root-talos-guidelines) — the kind that
"make the Talos app actually work", editable "**only by Talos developers**" and shipped via
releases. That page lists **UI** among its examples, and Root guidelines are "**compiled into the
app**", not on disk for a user or an AI to edit.

So a foundation sits at **rank 1** of the [authority order](Talos-Guidelines#authority-order),
where the AI-editable column reads `❌ Never`. [Self-improver](Sub-function-Self-improver) may
propose changes to Editable Talos Guidelines and Project Library content; it may
[never modify Root Talos Guidelines](Safeguards-and-Autonomy#limits-on-ai-self-modification).

A foundation therefore changes the way every other SPEC page changes: a human decides it, a
[Decision Log](Decision-Log#design-decisions) row records it, and the wiki edit lands in the same
PR as the code.

---

## What a foundation is not

- **Not a token file.** There are no Talos design tokens, because there are no Talos values.
- **Not a component catalog.** Components are SwiftUI's. A foundation decides how Talos uses them,
  never what they are made of.
- **Not a second copy of a rule stated elsewhere.** "An issue that restates the spec in its own
  words is a second source of truth, and second sources of truth drift. Cite and quote instead"
  ([Engineering Standards](Engineering-Standards#issues-are-never-independent-of-the-spec)). These
  pages quote and link. Where one of them appears to restate a rule, the linked page wins.

---

## The five foundations

| Foundation | Decides |
| --- | --- |
| [Accessibility](Foundations-Accessibility) | The mechanisms behind the release gate — text size, VoiceOver, Reduce Transparency and Reduce Motion, contrast, and how each is verified |
| [Interaction & Keyboard](Foundations-Interaction-and-Keyboard) | The binding shortcut map, focus rules, the stop guarantee, and why Return never approves an irreversible action |
| [Content & Voice](Foundations-Content-and-Voice) | How Talos words its own copy, why it never says "I", approval and error copy, the product lexicon, and localization scope |
| [States & Feedback](Foundations-States-and-Feedback) | The five states every surface owes, honest progress, denial versus failure, and notifications |
| [Tone](Foundations-Tone) | The shape of a response — concise by default, one topic, every reference linked, structure over prose, and a decision put to the user as a poll |

Read them in that order. Accessibility constrains the other four, interaction constrains what the
copy can assume, and Tone constrains the shape of what Content & Voice words.
