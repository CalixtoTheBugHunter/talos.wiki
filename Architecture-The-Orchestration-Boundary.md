# Architecture: The Orchestration Boundary

This is the **most important architectural rule in Talos**. Everything else follows from it.

> ## Talos is a bridge between user and AI Models for agentic software development.

The connected AI agents perform every MCP and CLI action. Talos orchestrates that work and acts
as the bridge between the user and the agents.

---

## How a message actually flows into Talos workflow

Here is the happy path, end to end:

```
1. You type a natural-language message in the Session Console.
2. Talos assembles context: the sub-function's guideline set, Spec Drive,
   Connectors, Board state, Safeguards, and relevant memories.
3. Talos hands prompt + context to the CONNECTED AGENT CLI (a process it spawns).
4. The agent CLI talks to its model provider, reasons, and runs its own tool calls.
5. Every mutating tool call is intercepted by the Safeguards gate before it
   executes — you approve or deny.
6. Talos streams the agent's output back to you, then records the session,
   tokens, and outcome.
```

As a diagram:

```
  You ──▶ Talos ──▶ agent CLI ──▶ model provider
            │       (Claude Code)      │
            │  ▲         │  ▲          │
            │  │         ▼  │          │
            │  │    Safeguards gate ◀──┘
            │  │    (approve / deny)
            ▼  │
  You ◀── Talos
```

Talos is on the **left of the agent, never to the right of it.** The agent CLI owns the model
call, the agent loop, and its own authentication. Talos never sees the provider.

### The common misreading

The most frequent mental-model error is collapsing "agent CLI" and "model" into one box:

| ❌ Wrong | ✅ Right |
| --- | --- |
| `You → Talos → AI model → Talos → You` | `You → Talos → agent CLI → model provider` |

Both diagrams look the same from the user's chair, which is exactly why the error is easy to make.
But the wrong one implies Talos holds an API key and speaks a provider protocol — and building it
that way violates [MVP Definition of Done](MVP-Definition-of-Done) item 11, which is checkable by
grep. If you find yourself reaching for an HTTP client, the model has drifted.

A second, subtler misreading is treating step 5 as part of the agent's reply. It is not — it
**interrupts** the reply. The gate sits between the agent's intent and actual execution. That
interception is the difference between an orchestrator and a passthrough.

### What is persistent context, and what is not

The [Project Library](Project-Library) and [Editable Talos Guidelines](Talos-Guidelines) are the
persistent context assembled into every prompt. One thing that looks like context is not:

| Assembled into the prompt | Never leaves Talos |
| --- | --- |
| Editable Talos Guidelines (per sub-function) | [Root Talos Guidelines](Talos-Guidelines#root-talos-guidelines) — compiled into the app |
| [Spec Drive](Project-Library#spec-drive) | Model API keys — Talos holds none |
| [Connectors](Project-Library#connectors), [Board](Project-Library#board) state | |
| [Safeguards](Project-Library#safeguards) | |
| Relevant [memories](Essential-Tools#local-persistent-memories) | |

Safeguards appear in both roles, and the distinction matters: the copy in the prompt is
**advisory** — it tells the agent what the rules are. The gate in Talos is **enforcement** — it is
what makes the rules true when the agent ignores them, whether through error or through
[prompt injection](Safeguards-and-Autonomy#prompt-injection-posture).

The [sub-functions](Home#how-talos-works) are not different pipelines. They are different **modes**
of this one pipeline — different guideline sets, different autonomy tiers, different triggers.

---

## Division of responsibility

| Talos owns | The connected agent owns |
| --- | --- |
| Which agent runs, and when | The agent loop and reasoning |
| Assembling the prompt/context from the [Project Library](Project-Library) | Tool calling, MCP, and CLI execution |
| Enforcing [Safeguards](Safeguards-and-Autonomy) before an action runs | Reading and writing project files |
| Presenting approvals to the user | Talking to the model provider |
| Recording sessions, tokens, and outcomes | Its own auth and billing |
| Scheduling, notifications, and history | |

---

## Consequences that must hold at all times

These are testable. Item 11 of the [MVP Definition of Done](MVP-Definition-of-Done) checks them.

- Talos ships **no** API client for Anthropic, Google, Amazon Bedrock, OpenAI, or Ollama.
- Talos ships **no** MCP client of its own. MCP servers are configured *for the agent*; Talos
  writes that configuration and reads its results.
- Talos holds **no** model API keys. Agent CLIs use their own existing authentication.
- **If a feature can only be built by Talos calling a model directly, that feature is out of
  scope.**

That last line is a scope rule, not a preference. It is the cheapest way to keep Talos small,
keep it out of the credential business, and keep token spend on the user's own subscription where
they can see it.

---

## Agent adapters

Each supported agent is a **thin adapter** declaring:

- how to launch it
- how to pass a prompt
- how to stream its output
- how to detect a tool call or a permission request
- how to report token usage
- how to stop it

**Adding an agent means writing one adapter, never touching Talos core.**

### Only the adapter layer spawns a process

Talos runs [unsandboxed](Technology-and-Distribution#why-unsandboxed-is-safe-here) so that it can
spawn agent CLIs, so the question is never *whether* Talos spawns a process — it is *where*.

**Only the agent adapter layer may spawn a subprocess. No other part of Talos may.** Spawning is an
adapter capability ("how to launch it", above), and confining it to one place is what keeps
[MVP DoD](MVP-Definition-of-Done) item 11 checkable by the compiler rather than remembered by a
reviewer.

Two rules follow, and both are testable:

- A spawn anywhere outside the adapter layer is a **defect**, whatever it is for.
- Whatever spawns must be able to kill: the user can
  [stop any running session immediately, and stop means the process is killed](Safeguards-and-Autonomy#rules).

| Agent | Status |
| --- | --- |
| Claude Code | First-class adapter at MVP |
| Gemini CLI | Adapter-ready target |
| Codex CLI | Adapter-ready target |
| Any Ollama-backed agent CLI | Adapter-ready target |

Claude Code is the only MVP adapter because it has a stable session-log format, which the
[Monitor Screen](Essential-Tools#monitor-screen) depends on for token parsing.

A project may configure **more than one agent**, and Talos orchestrates which one handles which
job.

---

## The shared session model

All four sub-functions run through **one session pipeline**, so MVP work directly enables
post-MVP work:

```
intent
  → sub-function selects guideline set
  → Talos assembles context from Project Library
  → Safeguards pre-check
  → agent adapter runs the agent
  → stream output to console
  → each mutating tool call hits the Safeguards gate
  → approve / deny
  → session record written
  → tokens + outcome to Monitor Screen
  → memories updated
```

[Assistant](Sub-function-Assistant) and [Automator](Sub-function-Automator) enter this pipeline
from a **user action**. [Advisor](Sub-function-Advisor) and
[Self-improver](Sub-function-Self-improver) will enter it from the **scheduler**.

That is the only difference between them, and it is why the structure must be built once, now.
Getting this right in the MVP is what makes the two post-MVP sub-functions a feature flag rather
than a refactor.
