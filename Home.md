---
    type: Index
    title: Talos
    description: "Entry point and page index for the Talos wiki, the SPEC-driven source of truth for a macOS Software Development Orchestrator."
    tags: [index, overview]
    timestamp: 2026-10-31
---
# Talos

**A Software Development Orchestrator powered by the AI of your preference.**

Talos is a lightweight, high-performance macOS app for Apple Silicon, built with SwiftUI and
Liquid Glass design, that lets developers manage software projects mostly through natural
language.

Talos is the bridge between the user and their AI agents. It is open source, free, and
community maintained.

> **The one rule that defines everything else:** Talos is a bridge between user and AI Models for agentic software development. Your connected agents perform every MCP and CLI action. Talos
> orchestrates that work. See [Architecture: The Orchestration Boundary](Architecture-The-Orchestration-Boundary).

---

## How Talos works

Talos has four **sub-functions** that use AI to help you deliver software, and each is driven by
guidelines that both you and Talos can edit — so Talos gets cheaper in tokens and better at its
job over time.

| Sub-function | Activation | What it does | Status |
| --- | --- | --- | --- |
| [Assistant](Sub-function-Assistant) | User selection | Helps you manually achieve your goals | **MVP** |
| [Automator](Sub-function-Automator) | User selection | Performs activities directly through your AI agent | **MVP** |
| [Advisor](Sub-function-Advisor) | Automatic schedule | Finds what could be improved and suggests it | 🔜 Coming soon |
| [Self-improver](Sub-function-Self-improver) | Automatic schedule | Makes Talos itself more effective and cheaper | 🔜 Coming soon |

Talos also installs and manages a [Project Library](Project-Library) for each project — the
thing that makes a project usable by AI agents. It has five parts: **AI Agent**, **Spec Drive**,
**Connectors**, **Board**, and **Safeguards**.

---

## Start here

- **New to Talos?** → [Vision & Principles](Vision-and-Principles)
- **Want to understand the architecture?** → [Architecture: The Orchestration Boundary](Architecture-The-Orchestration-Boundary)
- **Just want to see how a message flows?** → [How a message actually flows](Architecture-The-Orchestration-Boundary#how-a-message-actually-flows-into-talos-workflow)
- **Setting up a project?** → [Project Library](Project-Library)
- **Worried about what Talos can do on its own?** → [Safeguards & Autonomy](Safeguards-and-Autonomy)
- **Building a Talos surface?** → [Design System](Design-System)
- **Want to contribute?** → [Contributing](Contributing) and [Engineering Standards](Engineering-Standards)

---

## MVP definition of done

Talos v1.0 ships when all of the following are true. Full detail:
[MVP Definition of Done](MVP-Definition-of-Done).

1. A user installs via DMG or Homebrew, launches, and completes the Starting Guide.
2. A project is added, and Talos generates a valid `.talos/` with all five Project Library parts.
3. Claude Code is connected as an agent adapter and drives a real session end to end.
4. Assistant answers a real question about the project using Spec Drive context.
5. Automator performs a real mutation — moves a board item and opens a PR — with the Safeguards
   gate firing on each and a denial handled cleanly.
6. Advisor and Self-improver are visible and marked "Coming soon", with their data models in
   place.
7. The Monitor Screen shows tokens, estimated cost, duration, and success rate for every session
   run.
8. Chat history and local memories are browsable, exportable, and deletable.
9. Every performance budget is met.
10. Every accessibility gate is met.
11. No model API client, no MCP client, and no model API key exists anywhere in the Talos
    codebase.

---

## Page index

Every page in this wiki, grouped by its `type`. Each description is the one in that page's
[header](Contributing#page-header).

| Page | Type | Description |
| --- | --- | --- |
| [Vision & Principles](Vision-and-Principles) | Principles | What Talos is, the principles every decision follows, and the budgets that make them testable. |
| [Architecture: The Orchestration Boundary](Architecture-The-Orchestration-Boundary) | Architecture | The most important architectural rule: Talos orchestrates and the connected AI agents perform every MCP and CLI action. |
| [Technology & Distribution](Technology-and-Distribution) | Architecture | Language, OS, architecture, sandboxing, distribution and update decisions for the Talos app. |
| [Sub-function: Assistant](Sub-function-Assistant) | Sub-function | The Assistant sub-function: user-selected, read-tier by default, helps the user manually achieve their goals. |
| [Sub-function: Automator](Sub-function-Automator) | Sub-function | The Automator sub-function: user-selected, write-tier and deny-by-default, performs activities directly through the AI agent. |
| [Sub-function: Advisor](Sub-function-Advisor) | Sub-function | The Advisor sub-function (post-MVP): runs on a schedule, finds what could be improved and suggests it. |
| [Sub-function: Self-improver](Sub-function-Self-improver) | Sub-function | The Self-improver sub-function (post-MVP): runs on a schedule and tunes Talos to be more effective and cheaper. |
| [Essential Tools](Essential-Tools) | Feature Spec | The tools the MVP must have to be useful, including the Monitor Screen, the Starting Guide and the accessibility gate. |
| [Project Library](Project-Library) | Feature Spec | The per-project configuration that makes a project usable by AI agents: AI Agent, Spec Drive, Connectors, Board and Safeguards. |
| [Session Console](Session-Console) | Feature Spec | The built-in agent session console: streaming agent output and tool calls, not a shell. |
| [Safeguards & Autonomy](Safeguards-and-Autonomy) | Feature Spec | Tiered, deny-by-default autonomy and the gate that makes running autonomous agents on real work safe. |
| [Talos Guidelines](Talos-Guidelines) | Feature Spec | The split between root guidelines only Talos developers edit and project guidelines both the user and Talos edit. |
| [App Shell & Navigation](App-Shell-and-Navigation) | Feature Spec | How many windows Talos has, which surface lives where, and what a notification brings the user back to. |
| [Design System](Design-System) | Design Foundation | Overview of the five design foundations every Talos surface inherits, so no surface decides them twice. |
| [Foundations: Accessibility](Foundations-Accessibility) | Design Foundation | The mechanism behind each accessibility release-gate requirement: what the platform provides, what Talos builds, and how each is proven. |
| [Foundations: Content & Voice](Foundations-Content-and-Voice) | Design Foundation | The words Talos writes in its own name and never writes, so its voice stays distinct from the agent's. |
| [Foundations: Interaction & Keyboard](Foundations-Interaction-and-Keyboard) | Design Foundation | How every action is reached, which key performs it, and which key is deliberately left unbound. |
| [Foundations: States & Feedback](Foundations-States-and-Feedback) | Design Foundation | The five states every surface owes, and the rule that every signal reports only what Talos actually knows. |
| [Foundations: Tone](Foundations-Tone) | Design Foundation | The shape of a response: its length, how many things it answers, how it carries references and how it puts decisions to the user. |
| [Contributing](Contributing) | Process | How to contribute to open-source Talos: license, rules that must not be violated, security reporting and the Claude skills workflow. |
| [Engineering Standards](Engineering-Standards) | Process | How Talos is built, tested, reviewed and released: toolchain, CI, the spec-driven board and review rules. |
| [Verification](Verification) | Process | How a release is verified on a developer machine for the gates CI cannot assert. |
| [Decision Log](Decision-Log) | Decision Log | Every binding decision in Talos with its short reasoning, append-only, plus the build order and open questions. |
| [MVP Definition of Done](MVP-Definition-of-Done) | Release Gate | The checklist that must all be true for Talos v1.0 to ship. |
| [Roadmap: Post-MVP](Roadmap-Post-MVP) | Roadmap | Post-MVP projects and the decision each one forbids the MVP from getting wrong. |

---

## Project facts

| | |
| --- | --- |
| **Author** | Paulinho ([@CalixtoTheBugHunter](https://github.com/CalixtoTheBugHunter)) |
| **Repository** | [CalixtoTheBugHunter/talos](https://github.com/CalixtoTheBugHunter/talos) |
| **License** | Apache-2.0 |
| **Platform** | macOS 26+, Apple Silicon only |
| **Status** | Pre-MVP |
| **Telemetry** | None. No analytics, no phone-home. |
| **Board** | [Talos Board](https://github.com/users/CalixtoTheBugHunter/projects/5) |
| **Decisions** | [Decision Log](Decision-Log) |
