---
    type: Process
    title: Contributing
    description: "How to contribute to open-source Talos: license, rules that must not be violated, security reporting and the Claude skills workflow."
    tags: [process, contributing, license]
    timestamp: 2026-10-31
---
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

### The contract you implement

Everything an adapter needs is in `Sources/TalosAdapters/`. Nothing below requires reading Talos
core, and an adapter never imports anything above its own module.

Conform to `AgentAdapter`, which is `Sendable`. Its members are the six capabilities above, and
there is no seventh:

| Capability | Member |
| --- | --- |
| How to launch it, and how to stream its output | `launch(_ configuration: AgentLaunchConfiguration) async throws -> AgentEventStream` |
| How to pass a prompt | `send(_ prompt: AgentPrompt) async throws` |
| How to detect a tool call or a permission request | The typed events on the stream, plus `resolve(_ requestID:with:) async throws` to carry a decision back |
| How to report token usage | `tokenUsage() async -> TokenReport` |
| How to stop it | `stop() async` |

Detection takes two members because surfacing a request and carrying back the answer are the two
halves of one obligation. Splitting them does not add a capability.

**What you receive.** `AgentLaunchConfiguration` is the working directory and the exact environment
for the child; nothing is inherited that it does not name. `AgentPrompt` is the prompt Talos
assembled — transport it unchanged. How your agent is invoked, with which executable, arguments, and
flags, is your adapter's knowledge and appears nowhere else.

**What you emit.** `AgentEventStream` is `AsyncThrowingStream<AgentEvent, any Error>`, returned by
the launch so no event can arrive before there is somewhere to put it. `AgentEvent` has four cases:

- `output(AgentOutputChunk)` — one incremental piece, on `standardOutput` or `standardError`, as it
  arrived. Never a buffered whole: the console shows output as it happens and cannot be fed by an
  adapter that waits for completion.
- `toolCall(AgentToolCall)` — the agent stating what it intends to do: the tool as the agent named
  it, and `targets` — every path, URL, or command the call acts against, as a list. A list because an
  approval prompt names [counts and paths](Foundations-Content-and-Voice), and one string cannot
  carry four files without Talos parsing it back apart.
- `permissionRequest(AgentPermissionRequest)` — the agent's CLI asking a question of its own accord.
- `terminated(AgentTermination)` — the last event. The stream finishes after it.

The stream throws only for a Talos-side read failure. The agent's own abnormal exit is a
`terminated` event carrying `.exited(code:)` and the agent's own last output, because
[a crash is attributed to the agent](Foundations-States-and-Feedback#errors) and never paraphrased.

**No event is dropped, and none is buffered without a bound.** `yield` never suspends, so an adapter
outrunning its consumer has to choose — and both obvious choices are defects: a dropped `toolCall` is
an action that never reached the gate, a dropped `output` chunk
[truncates a word the agent streamed back](Foundations-Tone), and unbounded buffering spends the
[active-memory budget](Vision-and-Principles#budgets-that-make-the-above-testable) on a fast agent.
So the backpressure is yours and it belongs at your source: read the child's pipe at the rate you can
yield, rather than draining it into a queue.

**The tool name is not an action type.** `AgentToolCall.name` is the tool as your agent named it, and
mapping it onto the [`taxonomy: 1` action type](Safeguards-and-Autonomy#the-action-type-taxonomy) the
gate classifies against is **your adapter's work** — for the same reason parsing your own log format
is. Nothing in Talos core switches on that string. See
[decision 73](Decision-Log#engineering-decisions); the field carrying the mapped name arrives with
the classifier.

**Five guarantees a conformance holds.** The first three are checked in
`Tests/TalosAdaptersTests/`. The fourth is checked there as a contract — no shape for a partial stop,
the run over, the stream closed, callable with an approval pending — while *nothing survives* is
asserted against a real process tree by
[the first adapter that spawns one](https://github.com/CalixtoTheBugHunter/talos/issues/52), because
nothing in the contract module spawns. The fifth is checked in CI by `spec-guard`, over every module
by path rather than by test:

1. **A tool call and a permission request are never the same event.** They arrive on the same stream
   in a similar shape, and [collapsing them removes the gate](Architecture-The-Orchestration-Boundary#a-tool-call-and-a-permission-request-are-two-events).
2. **Never answer a permission request.** Surface it, and carry back only the decision `resolve` was
   given. An adapter-supplied answer produces an audit record naming a user who never decided — so
   never launch a CLI in a mode that suppresses or pre-approves its own prompts. For the same reason,
   derive `toolName`, `targets`, and `connectorAccess` only from the CLI's structured tool-use fields,
   never by scanning its free-text output for an embedded instruction — see
   [prompt-injection posture, for adapter authors](Safeguards-and-Autonomy#for-adapter-authors).
3. **A token count you cannot parse is absent, and says why.** Return
   `TokenReport.unavailable(_:)` with a typed reason and the agent version, never
   `.measured` with zeros. `tokenUsage()` cannot throw: a lost observation is not a lost right to
   work, and [the session still runs](Essential-Tools#when-the-log-format-changes).
4. **`stop()` kills the tree.** It neither throws nor returns a value, deliberately — there is no
   shape here for a signal that was merely sent.
   [A surviving child is a failed stop, not a partial one](Safeguards-and-Autonomy#stop-kills-the-tree).
   It is callable while a permission request waits unresolved, which is the state a session sits in
   longest.
5. **Only your module spawns.** `TalosAdapters` is the one module permitted to start a subprocess.
   The spawn happens inside `launch` and nowhere else.

**How Talos finds you.** Register a factory with `AgentAdapterRegistry` under the exact string a
user writes as `adapter:` in [`.talos/agents.yaml`](Project-Library#ai-agent). The factory returns a
fresh adapter per resolution, because an adapter holds one run. That name is a **public config
contract**: it is matched exactly, it is never reused for a different meaning, and an unknown name
fails naming the file, the value, and the fix rather than falling back to something else.

**The registry is the only validator of that name**, so registering is the whole of it — no list in
Talos core also has to learn your name. The parser reading `agents.yaml` carries the value through
verbatim and checks only that one is present, per
[decision 72](Decision-Log#engineering-decisions). A second list would reject an adapter that exists
and accept one that does not, and keeping it would have made "never touching Talos core" false for
every agent past the shipped set.

`AgentAdapter` itself names no agent and no model provider, and it stays that way — the moment it
names one, agent knowledge has become core knowledge and the claim at the top of this section is no
longer true.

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

## Page header

Every wiki page opens with a short YAML header in
[Open Knowledge Format](https://github.com/GoogleCloudPlatform/knowledge-catalog) (OKF v0.1), so
agents and search tools can index a page without parsing its prose
([decision 104](Decision-Log#process-decisions)):

```yaml
---
    type: Feature Spec
    title: Session Console
    description: "The built-in agent session console: streaming agent output and tool calls, not a shell."
    tags: [mvp, console, sessions]
    timestamp: 2026-09-23
---
# Session Console
```

Every field line is **indented four spaces**. That is still valid YAML, and it is what makes the GitHub
wiki show the header as a small code box under a rule instead of a run-on heading — the wiki does not
parse frontmatter, so an unindented header renders as raw text.

| Field | Rule |
| --- | --- |
| `type` | **Required.** One of: `Index`, `Principles`, `Architecture`, `Sub-function`, `Feature Spec`, `Design Foundation`, `Process`, `Decision Log`, `Release Gate`, `Roadmap`. A new type is a new decision, not a new spelling. |
| `title` | The page's `# H1`, word for word. |
| `description` | One sentence saying what the page decides. Quote it if it contains `:` or `#`. |
| `tags` | Two to four lowercase tags. Reuse existing ones (`mvp`, `post-mvp`, `design`, `safety`, `process`, `release`, `agents`, …) before inventing one. |
| `timestamp` | The date (`YYYY-MM-DD`) of the page's last content change. A PR that edits a page bumps it. |
| `resource` | Optional. Only for a page that documents an external object, linked by URL. |

A new page gets a header **and** a row in [Home's page index](Home#page-index), with the same
`description`. `_Sidebar` and `_Footer` get no header, because GitHub renders them on every page.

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
