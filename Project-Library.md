# Project Library

Everything the user configures per project so it can be driven through Talos. The Project Library
is **what makes a project usable by AI agents**.

It has five parts: [AI Agent](#ai-agent), [Spec Drive](#spec-drive),
[Connectors](#connectors), [Board](#board), and [Safeguards](#safeguards).

---

## Where it lives

Project Library configuration is **versioned in the project repository** under `.talos/`, so it:

- is reviewable in pull requests
- travels with the project
- makes [Talos Teams](Roadmap-Post-MVP) nearly free later

Secrets are **never** written there — API keys and tokens live only in the **macOS Keychain**.

```
.talos/
  project.yaml        # project identity, which agents, which sub-functions enabled
  agents.yaml         # agent adapters + MCP/CLI wiring (references to secrets, never secrets)
  spec.yaml           # Spec Drive location(s) and sync rules
  connectors.yaml     # repo, monitoring, deployment, testing connections
  board.yaml          # board provider + column/state mapping
  safeguards.md       # project safeguards (human-readable, agent-readable)
  guidelines/
    assistant.md      # Editable Talos Guidelines, per sub-function
    automator.md
    advisor.md        # present but inert until Advisor ships
    self-improver.md  # present but inert until Self-improver ships
  .gitignore          # ignores local/
  local/              # NEVER committed: session cache, indexes, scratch
```

Everything under `.talos/` is **plain text**. A human can read and edit it without Talos, and any
agent can read it.

Talos-authored and [Self-improver](Sub-function-Self-improver)-authored changes go through git
like any other change, which gives you free history of what changed and why.

---

## AI Agent

The most crucial configuration: **which AI agent Talos will drive for this project.**

Talos declares the agent, its adapter, its MCP servers, and its allowed CLIs. It does **not** hold
the credentials — the agent CLI uses its own existing authentication.

More than one agent may be configured, and Talos orchestrates the use of each.

See [Architecture: The Orchestration Boundary](Architecture-The-Orchestration-Boundary#agent-adapters)
for the adapter model and supported agents.

---

## Spec Drive

The directory that holds the **source of truth** for the project.

**Every project MUST have one** to do SPEC-driven development. Changes follow the business needs
recorded there, and the specs are kept up to date as work happens.

Specs also contain **DRAFT** items — work planned for the future — so Talos can **proactively
scale the application toward them**.

Talos may edit the specs when the user decides it should.

**Examples:** Confluence, GitHub Wikis.

---

## Connectors

Every connection Talos needs so the agent can change the software.

**Examples:** GitHub repo, monitoring tools, deployment tools, testing tools.

**Prefer MCP tools, then CLI** — CLI is a valid way to connect.

Any action against a system **not declared** in `connectors.yaml` is
[never allowlistable](Safeguards-and-Autonomy#what-is-never-allowlistable).

---

## Board

A board where each task is organized according to the project's needs.

**Examples:** Jira, GitHub Projects.

Talos moves, creates, and handles board items according to the needs of each session.

`board.yaml` maps the provider's real columns to Talos's internal states, so **no
provider-specific assumptions leak into Talos core**. Swapping Jira for GitHub Projects is a
config change, not a code change.

---

## Safeguards

Shared guidelines for safeguards. May also live in Confluence or GitHub Wikis, but it is
**different from the specs**:

| | |
| --- | --- |
| **Specs** | The business rules of the application |
| **Safeguards** | Guidelines for security, security in prompting, commands, accessibility for human-usable tools, budget for paid services, and any other relevant concern |

Safeguards are the **highest-authority project-level document**. They are
**never editable by AI** — see [authority order](Talos-Guidelines#authority-order) and
[limits on AI self-modification](Safeguards-and-Autonomy#limits-on-ai-self-modification).
