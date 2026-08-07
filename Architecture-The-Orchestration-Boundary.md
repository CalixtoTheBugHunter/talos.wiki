# Architecture: The Orchestration Boundary

This is the **most important architectural rule in Talos**. Everything else follows from it.

> ## Talos never talks to a model API. Talos never implements an agent loop.

The connected AI agents perform every MCP and CLI action. Talos orchestrates that work and acts
as the bridge between the user and the agents.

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
