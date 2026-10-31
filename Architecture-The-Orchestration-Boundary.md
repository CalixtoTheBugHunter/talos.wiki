---
    type: Architecture
    title: "Architecture: The Orchestration Boundary"
    description: "The most important architectural rule: Talos orchestrates and the connected AI agents perform every MCP and CLI action."
    tags: [architecture, agents, boundary]
    timestamp: 2026-09-14
---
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

That sentence constrains the six capabilities above, not merely the file count. Each rule below
exists because an adapter can satisfy the list loosely and still force a core change on the next
agent — and the second adapter is where that cost is discovered, by a contributor rather than by
whoever wrote the first one.

### A tool call and a permission request are two events

**An adapter reports a tool call and a permission request as distinct, separately typed events —
never as one.** A tool call is the agent stating what it intends to do, and it is what the
[Safeguards gate](Safeguards-and-Autonomy) intercepts. A permission request is the agent CLI asking
for consent of its own accord, which is a question put to Talos rather than an intent to run.

Collapsing them removes the gate. Both arrive on the same stream in a similar shape, so a single
event type makes the distinction a matter of which string the adapter happened to match, and the
[interception that separates an orchestrator from a passthrough](#the-common-misreading) becomes
accidental rather than structural.

**An agent CLI's own permission prompt is never a Talos approval.** An adapter surfaces the request
and carries back the decision the gate produced; it never answers on the user's behalf, and it never
launches its CLI in a mode that suppresses or pre-approves the CLI's own prompts. An adapter that
confirms a prompt itself has granted consent no user gave, and the
[audit log](Safeguards-and-Autonomy#rules) then names an actor who never decided.

### The CLI's own configuration is how it authenticates

**An adapter launches its CLI with the user's own CLI configuration loaded, and with no
project-level or repository-level configuration loaded.** "Agent CLIs use their own existing
authentication" is a
[consequence that must hold at all times](#consequences-that-must-hold-at-all-times), and that
authentication is not something Talos can supply — it is a provider selection, a profile, a region,
or a stored login, and it lives in the CLI's own settings. An adapter that suppresses every settings
source hands the CLI no credentials at all, so the session never reaches a model and the run fails
before the first turn.

Project and repository configuration is excluded for a different reason, and the asymmetry is the
point: the user's configuration is the user's own, while a project's is whatever the cloned
repository happened to commit. Loading the latter would run a checked-in hook the moment a session
starts on an unfamiliar repository — code nobody asked for, executing because a project was opened.

**Loading the user's configuration does not relax [the gate](Safeguards-and-Autonomy#rules).** A
mutating tool call is held by the adapter's own gate regardless of what the user's configuration
says about it, because the gate's hold is a refusal and a refusal is not overridden by another
source's approval. An adapter must verify that on the CLI it wraps rather than assume it: if a
foreign approval *can* release a call the gate held, that CLI cannot be launched with foreign
configuration loaded at all, and the adapter's report says so.

The cost is stated rather than hidden. A user's own configuration may **block** a call the gate
allowed, and may add its own context to a turn — so a denial the user did not make in Talos can
appear as the agent reporting a blocked tool, and Talos is no longer the only author of what reaches
the model. Both are visible in the [session console](Session-Console) as the agent's own output;
neither is recorded as a Talos [gate decision](Safeguards-and-Autonomy#rules), because Talos did not
make one.

### The adapter reports tokens as structured data

**Token usage crosses the adapter boundary as structured data — counts and a model name — never as
text for Talos core to parse.** Each agent CLI reports usage in its own shape, so whichever side
parses it holds per-agent knowledge. Keeping the parser inside the adapter is what lets the
[Monitor Screen](Essential-Tools#monitor-screen) map counts against
[price tables shipped with the app](Essential-Tools#how-cost-is-measured) without ever learning a log
format.

A Monitor that parsed agent output itself would make every new agent a core change, which contradicts
the rule above. The log format is also the most volatile part of an agent CLI — it changes on that
CLI's release schedule, not Talos's — so the code tracking it belongs in the one module a contributor
is expected to rewrite.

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
  [stop any running session immediately, and stop means the process is killed](Safeguards-and-Autonomy#rules) —
  [the whole process tree](Safeguards-and-Autonomy#stop-kills-the-tree), not the process Talos holds a
  handle to.

| Agent | Status |
| --- | --- |
| Claude Code | First-class adapter at MVP |
| Gemini CLI | Adapter-ready target |
| Codex CLI | Adapter-ready target |
| Any Ollama-backed agent CLI | Adapter-ready target |

Claude Code is the only MVP adapter because it has a stable session-log format, which its adapter
parses into the structured token report the [Monitor Screen](Essential-Tools#monitor-screen)
consumes.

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

### When a session ends

A session ends when the adapter emits its terminating event, and for a headless CLI that exits once
per turn — Claude Code's `-p` mode — "the process exited" is not the same as "the session is over."
Per [decision 80](Decision-Log#engineering-decisions):

> A clean exit with **no pending permission request** ends the session. A clean exit **with** a
> pending permission request is a turn boundary only, and the session continues when the gate's
> decision is carried back to the agent.

So an adapter for a one-shot CLI does not absorb every clean exit and wait for an external stop — a
completed turn with nothing left to approve terminates the session itself, and only a turn that
deferred a permission stays open for the resumed turn that answers it.

A running session is also bounded by a **response-liveness timeout** — [decision
81](Decision-Log#engineering-decisions) — which ends a session that produces nothing for too long
as **Failed**, while it is *not* waiting on the [Safeguards gate](Safeguards-and-Autonomy#the-gate-fails-closed);
the gate wait itself is never on a clock.
