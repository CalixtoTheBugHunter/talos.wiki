---
    type: Sub-function
    title: "Sub-function: Automator"
    description: "The Automator sub-function: user-selected, write-tier and deny-by-default, performs activities directly through the AI agent."
    tags: [mvp, sub-function, agents, safety]
    timestamp: 2026-08-07
---
# Sub-function: Automator

**Status: MVP** — ships in v1.0.

| | |
| --- | --- |
| **How to activate** | User selection |
| **Autonomy tier** | Write-tier, deny-by-default |

---

## How it works

Automator uses the [Project Library](Project-Library) skills to perform activities **directly**
through the AI agent's tools.

This is the sub-function that does the work for you. Where
[Assistant](Sub-function-Assistant) proposes, Automator acts — through your connected agent, with
the [Safeguards](Safeguards-and-Autonomy) gate on every mutation.

## Examples of usage

- Creating, playing, and moving [board](Project-Library#board) items
- Opening, reviewing, or testing pull requests
- Creating workflows, infrastructure, AI tools and skills
- Running POCs or spikes

## Autonomy

Automator runs at **write tier, deny-by-default** (see
[Safeguards & Autonomy](Safeguards-and-Autonomy#tiers)).

Every mutation is either:

1. **Allowlisted** for that project and that action type, or
2. **Approved in the moment** by you.

Irreversible and outward-facing actions — pushing to a protected branch, merging a PR, deploying,
deleting, spending money — **always** require in-the-moment approval and can never be
allowlisted. Not ever. See
[what is never allowlistable](Safeguards-and-Autonomy#what-is-never-allowlistable).

A denial is a normal outcome. The agent is told it was denied, continues, and never silently
retries the same denied action.

## Guidelines

Automator's behavior for a given project is driven by
`.talos/guidelines/automator.md` — an [Editable Talos Guideline](Talos-Guidelines#editable-talos-guidelines).

## Pipeline

Automator enters the [shared session pipeline](Architecture-The-Orchestration-Boundary#the-shared-session-model)
from a user action. Each mutating tool call the agent attempts hits the Safeguards gate before it
executes.
