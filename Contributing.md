# Contributing

Talos is **open source, free, and community maintained**. Contributions are welcome.

---

## License

Talos is licensed under **Apache-2.0**.

It was chosen over MIT for the explicit **patent grant**, and over AGPL-3.0 because copyleft would
block adoption and contribution inside companies — which is where most of Talos's users work. Any
company can adopt Talos internally without a legal review cycle.

By contributing, you agree your contribution is licensed under Apache-2.0.

---

## Before you write code: read the constraints

Talos has **hard constraints** that are rejected rather than negotiated. A PR that violates one
will be closed regardless of code quality. In order of how often they get violated by accident:

1. **[The orchestration boundary](Architecture-The-Orchestration-Boundary)** — Talos never talks to
   a model API and never implements an agent loop. No API clients, no MCP client, no API keys. If a
   feature can only be built by Talos calling a model directly, that feature is out of scope.
2. **[Vision & Principles](Vision-and-Principles)** — the six "Talos is not" constraints.
3. **[The performance budgets](Vision-and-Principles#budgets-that-make-the-above-testable)** — idle
   memory, launch time, token overhead. These are release gates.
4. **[Safeguards & Autonomy](Safeguards-and-Autonomy)** — deny-by-default tiers. Nothing may widen a
   tier, and nothing may make an irreversible action allowlistable.
5. **[Accessibility](Essential-Tools#accessibility)** — a release gate, not a backlog item.

This wiki is the **SPEC-driven source of truth**. When the wiki and the code disagree, **the wiki
wins and the code is a bug.**

---

## The easiest high-value contribution: an agent adapter

Talos supports one agent at MVP (Claude Code) and is designed so that **adding an agent means
writing one adapter and never touching Talos core.**

An adapter declares:

- how to launch the agent
- how to pass a prompt
- how to stream its output
- how to detect a tool call or a permission request
- how to report token usage
- how to stop it

Wanted: **Gemini CLI**, **Codex CLI**, and **Ollama-backed agent CLIs**.

If writing an adapter requires changing Talos core, that is a bug in Talos core — please open an
issue rather than working around it.

---

## Technical baseline

| | |
| --- | --- |
| Language / UI | Swift, SwiftUI with native Liquid Glass |
| Minimum OS | macOS 26 |
| Architecture | Apple Silicon only (arm64) |
| Persistence | SQLite + plain-text files in `.talos/` |
| Secrets | macOS Keychain only — never on disk, never in `.talos/` |
| Telemetry | None. Do not add any. |

Full detail: [Technology & Distribution](Technology-and-Distribution).

---

## How to work: tests, commits, releases

Before opening your first PR, read [Engineering Standards](Engineering-Standards). The short
version:

- Tests use **Swift Testing**; **SwiftLint** and **SwiftFormat** run in CI as required checks.
- Commits and squash-merge PR titles follow
  **[Conventional Commits](Engineering-Standards#conventional-commits)** — the release changelog is
  generated from them.
- `main` requires a PR with 1 approval, green checks, **linear history**, and **signed commits**.
- Releases are **tag-driven**. Nothing is built by hand.
- A PR that touches behavior described in this wiki updates the wiki in the **same PR**.

That last one is the spec-driven part, and it is the rule most often missed. If your implementation
proves a spec wrong, **fix the spec** — do not work around it in code.

---

## If you contribute with an AI agent: use the skills

The repo ships **Claude Skills** in `.claude/skills/`, and they were built before the product on
purpose — they encode the constraints on this page so an agent contributing to Talos already knows
them, instead of being reminded in review.

Two kinds sit in `.claude/skills/`. **Workflow skills** carry a change through the
[dev cycle](Engineering-Standards#the-dev-cycle); **constraint skills** guard a specific hard
constraint and are run by whichever workflow skill is active.

The workflow skills, in the order a change meets them:

| Skill | Fires on | What it enforces |
| --- | --- | --- |
| `create-issue` | authoring, filing, or rewriting a backlog item, and closing one | [INVEST](Engineering-Standards#how-an-issue-is-authored-invest) on every leaf, the [full field set](Engineering-Standards#the-boards-field-set) on every item, binding lines quoted verbatim, a **SPEC GAP** block instead of an assumption — and [closing an item criterion by criterion](Engineering-Standards#closing-an-item-is-the-authoring-gate-run-backwards) |
| `review-epic` | closing an item that is an epic — invoked by `create-issue`, never entered directly | [The fast path](Engineering-Standards#closing-an-epic-the-review-epic-fast-path): every sub-issue actually `Done` on the board, the epic's own done condition against its Spec Pages, and a smoke test for regression — never the leaves' criteria restated |
| `execute-issue` | implementing a board item | [RIPER-5](Engineering-Standards#riper-5-how-an-agent-executes-an-issue) — no Execute without an approved Plan — and the [Status](Engineering-Standards#the-dev-cycle) transitions |
| `review-pr` | reviewing a PR | [Adversarial review](Engineering-Standards#review-is-adversarial-by-default) — refute the change, verify every acceptance criterion, the tests, and every constraint page touched |
| `update-spec` | changing this wiki | That a SPEC change is a [decision](Decision-Log), that binding changes are appended there rather than rewritten, and the [may-and-may-not-touch](#guidelines-you-may-and-may-not-touch) split |
| `spec-driven-change` | any Talos change | The four-step loop above — SPEC read first, board item linked, SPEC fixed in the same PR |

The constraint skills, run by the workflow skill whose trigger the change matches:

| Skill | Fires on | What it enforces |
| --- | --- | --- |
| `orchestration-boundary` | networking, adapters, MCP, credentials | The [one rule](Architecture-The-Orchestration-Boundary) — and that a feature needing a direct model call is out of scope |
| `safeguards-review` | tiers, the gate, allowlists, approval UI | The [tier model](Safeguards-and-Autonomy#tiers), the never-allowlistable set, and no dark patterns on approval |
| `agent-adapter` | adapter work | The six capabilities, and that no Talos core file may change |
| `gates-check` | UI, memory, launch, token overhead | The eight [budgets](Vision-and-Principles#budgets-that-make-the-above-testable) and the [accessibility gate](Essential-Tools#accessibility) |

These are skills for **developing Talos**. They are *not* the
[Editable Talos Guidelines](Talos-Guidelines#editable-talos-guidelines) that ship inside the product
for end users — different thing, different audience, different lifecycle.

A skill that hits something the SPEC does not answer raises a **SPEC gap** for a human decision and
the [Decision Log](Decision-Log). It does not guess, and neither should you.

---

## Guidelines you may and may not touch

| Kind | Who edits it |
| --- | --- |
| **[Root Talos Guidelines](Talos-Guidelines#root-talos-guidelines)** | Talos developers only, shipped via releases. Compiled into the app. |
| **[Editable Talos Guidelines](Talos-Guidelines#editable-talos-guidelines)** | Users and Self-improver, per project, in `.talos/guidelines/`. |

Respect the [authority order](Talos-Guidelines#authority-order). Nothing at runtime may override
Root Talos Guidelines or Project Safeguards.

---

## Reporting security issues

Please do **not** open a public issue for a security vulnerability, especially anything touching the
[Safeguards gate](Safeguards-and-Autonomy), secret handling, [prompt
injection](Safeguards-and-Autonomy#prompt-injection-posture), subprocess spawning, or the
notarized-build supply chain.

The primary path is **[GitHub private vulnerability reporting](https://github.com/CalixtoTheBugHunter/talos/security/advisories/new),
enabled on the repository** — the **Report a vulnerability** button on the
[Security tab](https://github.com/CalixtoTheBugHunter/talos/security). If that flow is unavailable to
you, contact [@CalixtoTheBugHunter](https://github.com/CalixtoTheBugHunter) directly as a fallback.
The full policy — scope, acknowledgement and fix timelines, supported versions, and coordinated
disclosure — lives in [`SECURITY.md`](https://github.com/CalixtoTheBugHunter/talos/blob/main/SECURITY.md)
at the repository root, because that is the file GitHub's own Security tab reads, not this wiki. See
[decision 67](Decision-Log#process-decisions).
