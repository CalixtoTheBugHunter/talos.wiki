---
    type: Sub-function
    title: "Sub-function: Assistant"
    description: "The Assistant sub-function: user-selected, read-tier by default, helps the user manually achieve their goals."
    tags: [mvp, sub-function, agents]
    timestamp: 2026-08-07
---
# Sub-function: Assistant

**Status: MVP** — ships in v1.0.

| | |
| --- | --- |
| **How to activate** | User selection |
| **Autonomy tier** | Read-tier by default |

---

## How it works

Assistant uses the [Project Library](Project-Library) intelligence to help the user **manually**
achieve their goals.

It is the sub-function you reach for when you are the one doing the work and you want the project
context — specs, connectors, board state, safeguards — brought to bear on your question.

## Examples of usage

- Manual coding
- Running manual tests
- Investigations
- Monitoring logs

## Autonomy

Assistant runs at **read tier** by default (see
[Safeguards & Autonomy](Safeguards-and-Autonomy#tiers)). It explains, finds, and proposes. It does
not mutate anything without approval.

Reads and local analysis never prompt you. The moment Assistant wants to change something, it
crosses into write tier and the Safeguards gate fires — which in practice means you are usually
better off switching to [Automator](Sub-function-Automator) for work that mutates.

## Guidelines

Assistant's behavior for a given project is driven by
`.talos/guidelines/assistant.md` — an [Editable Talos Guideline](Talos-Guidelines#editable-talos-guidelines).
You can edit it, and once [Self-improver](Sub-function-Self-improver) ships it will propose
improvements to it too.

That file declares its purpose, the context it wants assembled, its token ceiling, and its output
expectations.

## Pipeline

Assistant enters the [shared session pipeline](Architecture-The-Orchestration-Boundary#the-shared-session-model)
from a user action.
