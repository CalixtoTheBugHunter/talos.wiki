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

The **source of truth** for the project, held in a third-party system Talos connects to.

**Every project MUST have one** to do SPEC-driven development. Changes follow the business needs
recorded there, and the specs are kept up to date as work happens.

Specs also contain **DRAFT** items — work planned for the future — so Talos can **proactively
scale the application toward them**.

Talos may edit the specs when the user decides it should.

**GitHub Wikis at MVP**, behind a provider interface so Confluence and other tools are added
without touching Talos core — the same shape as the [Board](#board) mapping. A Spec Drive
lives where the team already writes its specs, and a Talos-only spec location would be a second
source of truth that nobody outside Talos maintains.

### When a project has no Spec Drive

**Talos adds the project anyway and records the absence as a declared state.** `spec.yaml` carries
an explicit *absent* value rather than an empty or missing key, so every part of Talos reads the
same answer to "where is the spec" and none of them has to infer it from silence. Refusing the
project would put a [blocking wall](Essential-Tools#starting-guide) on the first thing a user does,
and a first project usually has no Spec Drive yet.

Talos then **offers to create one, and never creates it silently.** Creating a Spec Drive writes to
a third-party system, so it is
[irreversible / outward-facing](Safeguards-and-Autonomy#tiers): it requires in-the-moment approval
and is never allowlistable. **Declining is a normal outcome** — the offer does not repeat as a
modal, the project stays fully usable, and the offer stays reachable from the project's
configuration. An onboarding step that scaffolds a remote wiki on the user's behalf spends their
namespace on a decision they were never shown.

[Assistant](Sub-function-Assistant) and [Automator](Sub-function-Automator) both still run, and
neither is disabled for the absence. **Every answer and every proposed change produced without spec
context is marked as such** — the labeling rule is
[missing context is labeled where the output is read](Foundations-States-and-Feedback#missing-context-is-labeled-where-the-output-is-read).
Blocking Automator instead would gate the [DoD](MVP-Definition-of-Done#checklist) item 5 path on a
condition the user may never resolve, and a sub-function that refuses to run reads as broken rather
than as unconfigured.

A project in this state still satisfies [DoD](MVP-Definition-of-Done#checklist) item 2 — all five
parts are present, and the Spec Drive part declares absence. The MUST above states what a project
needs in order to be driven well; it is not a condition Talos checks before opening one.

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

### When a human and Talos move the same item

A board is shared, so the state Talos read is not necessarily the state it is about to write over.

> **Talos detects a diverged item and asks. It never overwrites a change it did not read.**

Talos holds two values, and the pair is what makes a conflict nameable:

| | Where it comes from |
| --- | --- |
| **Expected** | The board state read when the session's [context was assembled](Architecture-The-Orchestration-Boundary#the-shared-session-model) — what Talos believes it is changing *from* |
| **Actual** | A `board.read` performed immediately before the write — what is really there now |

**Writes that change existing state re-read first; `board.item.create` does not.** A move or a field
update is changing something a human may have touched, and a new item has no prior state to diverge
from and nothing to overwrite. The expected value cannot supply the actual on its own: it is minutes
or hours old by the time the write happens, so alone it detects nothing. A background check is not
the alternative — [nothing polls](Foundations-States-and-Feedback#nothing-polls), and a provider that
pushes no field-change events leaves the pre-write read as the only honest moment to look.

When the two agree, the write proceeds; a matching re-read is not an approval and prompts nobody.
When they differ, Talos **stops before writing** and shows the item, the expected state, the actual
state, and **who set it and when** — then offers three outcomes:

| The user picks | What happens |
| --- | --- |
| **Keep the human's state** | The write is abandoned. The agent is told the item was superseded and continues |
| **Apply Talos's move** | The write proceeds over the newer state, which the user has now seen and chosen |
| **Open the item** | The board item opens so the user can decide with the full history in front of them |

**The conflict prompt is not a [Safeguards](Safeguards-and-Autonomy) approval, and it does not stand
in for one.** `board.item.move` is [write tier](Safeguards-and-Autonomy#write-tier) and may be
legitimately allowlisted, so the gate can be silent on a write this prompt still stops — the gate
asks whether Talos may act, and this asks which of two states is correct. A conflict prompt never
substitutes for a gate prompt, and an allowlist never suppresses it.

It does obey the same discipline as the gate, because it blocks a session the same way
([decision 26](Decision-Log#foundational-decisions)):

- **No timer.** It waits as long as the user needs; the session stays alive and
  [`⌘.` stays reachable](Foundations-Interaction-and-Keyboard#the-stop-guarantee-is-an-interaction-rule).
- **A prompt that cannot be presented abandons the write** and tells the agent, rather than assuming
  either state is the right one.
- Talos [notifies that a session needs the user](Foundations-States-and-Feedback#notifications), and
  **the choice is never made from the notification** — it is made where the divergence is shown.
- Abandoning is [recorded as denied, not as an error](Foundations-States-and-Feedback#denial-is-not-failure):
  nothing failed, and a superseded item is a normal outcome of a shared board.
- `↩` is unbound. The two outcomes are not symmetrical and the safe one is not obvious, so neither
  gets the key a user presses to get past a prompt.

**No new action type.** A conflict is the same action meeting a surprise, so `board.item.move` and
`board.item.update` are conflict-aware within their existing write tier and
[`taxonomy: 1`](Safeguards-and-Autonomy#the-action-type-taxonomy) is unchanged.

**This narrows the race window; it does not close it.** No supported provider offers a
compare-and-swap on an item's fields — GitHub Projects' field-update mutation takes no expected-value
precondition — so a human can still move an item between the re-read and the write. The guarantee is
therefore **no silent overwrite**, not *no conflict*: what the SPEC rules out is Talos discarding a
change nobody was shown. Claiming atomicity here would be a promise the provider cannot keep.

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

`safeguards.md` also declares the project's **context priority order** — the order in which
assembled context is dropped when it exceeds a sub-function's
[token ceiling](Talos-Guidelines#editable-talos-guidelines). It is declared here rather than in the
guideline file whose ceiling it serves, because a sub-function that could re-rank what it keeps could
hold its own context while dropping the project's. The rule, the pinned parts, and the compiled-in
default are specified in
[when assembled context exceeds the ceiling](Talos-Guidelines#when-assembled-context-exceeds-the-ceiling).
