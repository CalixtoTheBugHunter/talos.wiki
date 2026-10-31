---
    type: Sub-function
    title: "Sub-function: Advisor"
    description: "The Advisor sub-function (post-MVP): runs on a schedule, finds what could be improved and suggests it."
    tags: [post-mvp, sub-function, agents]
    timestamp: 2026-08-07
---
# Sub-function: Advisor

# 🔜 Coming soon

**Status: POST-MVP.** In v1.0 the Advisor UI surface exists and is visibly marked "Coming soon".

---

| | |
| --- | --- |
| **How to activate** | Automatic schedule; sends notifications to the user |

## How it works

Advisor analyzes the [Project Library](Project-Library) to identify cases where something could
be improved, and suggests them for user approval. When approved, it creates the necessary items on
the Project Library's [Board](Project-Library#board).

The loop is: **scan → suggest → you approve → board item created.** Advisor never acts on its own
findings.

## Examples of usage

- Edge cases
- Features that are missing
- UI/UX
- Security
- Accessibility (a11y)
- Performance
- Cost improvements
- Improving the performance of git workflows
- Suggesting missing skills or actions
- Other AI, DevOps, and infrastructure tooling

## What the MVP must deliver

Advisor does not run in v1.0, but v1.0 is not allowed to make it expensive to add later.
Requirements:

- The **UI surface exists** and is visibly marked "Coming soon".
- The **data model** is designed and stubbed.
- The **suggestion → approval → board-item pipeline** is designed and stubbed.
- The **scheduler interface** is designed and stubbed.

Enabling Advisor later must require **no refactor of Talos core**.

This is achievable because Advisor differs from the MVP sub-functions in exactly one way: it
enters the [shared session pipeline](Architecture-The-Orchestration-Boundary#the-shared-session-model)
from the scheduler instead of from a user action. Everything else is already built.

## Guidelines

`.talos/guidelines/advisor.md` is **present but inert** until Advisor ships. See
[Talos Guidelines](Talos-Guidelines).
