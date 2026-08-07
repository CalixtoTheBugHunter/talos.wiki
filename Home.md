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
- **Building a Talos surface?** → [Design System: Foundations](Design-System-Foundations)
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
