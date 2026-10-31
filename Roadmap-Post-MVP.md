---
    type: Roadmap
    title: "Roadmap: Post-MVP"
    description: Post-MVP projects and the decision each one forbids the MVP from getting wrong.
    tags: [post-mvp, roadmap]
    timestamp: 2026-08-07
---
# Roadmap: Post-MVP

These belong in the specs **now** so the system is architected to scale into them, but they are not
in the MVP.

The point of listing them this early is the right-hand column: each one names a decision the MVP is
not allowed to get wrong, because getting it wrong turns a later feature into a rewrite.

---

| Project | What it is | What MVP must not preclude |
| --- | --- | --- |
| **[Advisor](Sub-function-Advisor)** | Scheduled improvement suggestions | Scheduler interface + suggestion→approval→board pipeline stubbed |
| **[Self-improver](Sub-function-Self-improver)** | Scheduled guideline improvement | Proposal/approval data model + git-versioned guidelines |
| **Talos Hub** | A higher level grouping all related projects in the same workflow, so sub-functions run across different projects in one workflow | Project identity must be **stable and referenceable**; nothing may assume exactly one project per session |
| **SPEC Writer** | A Tool capable to create the SPEC for Project Library when the project does not have, starting from a reverse enginering from the Project code | |
| **Talos Teams** | Shared sessions across members of the same Hub or project | `.talos/` in the repo is already the shared substrate; keep all shareable state **out of local-only storage** |
| **Voice Usage** | Connect AI APIs to use Talos by voice and get voice responses | Intent handling must **not be coupled to typed text** specifically |
| **Visual Response** | Richer AI output — images, charts, tables, diagrams | Output rendering must be a **pluggable renderer**, not hardcoded to Markdown text |

---

## Why these constraints matter

**Talos Hub** fails if anything in the MVP hardcodes "the current project" as a singleton. Every
session record, memory, and board reference needs a project identifier from day one, even while
there is only ever one.

**Talos Teams** is nearly free *because* the [Project Library](Project-Library#where-it-lives) is
versioned in the repo rather than living in `~/Library/Application Support`. That single decision
is what turns a sync-layer project into a permissions project. Anything that quietly moves
shareable config into local-only storage undoes it.

**Voice Usage** fails if the sub-functions take a `String` from a text field and run with it. The
intent layer needs to be separable from its input method.

**Visual Response** fails if the [session console](Session-Console) assumes agent output is
Markdown text to be rendered one way. A renderer interface costs almost nothing now and is
invasive to retrofit.

---

## Not on the roadmap

For clarity, these were considered and **rejected**, not deferred:

- **Mac App Store distribution** — sandboxing breaks agent CLI spawning
  ([why](Technology-and-Distribution#explicitly-rejected))
- **Cross-platform support** — no real Liquid Glass outside native SwiftUI, and the memory cost
  violates the budgets
- **Talos calling model APIs directly** — violates
  [the orchestration boundary](Architecture-The-Orchestration-Boundary)
- **An embedded code editor** — Talos is not a VS Code wrapper
- **A PTY shell** — bypasses the [Safeguards gate](Safeguards-and-Autonomy)
