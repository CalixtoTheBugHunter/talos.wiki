---
    type: Feature Spec
    title: Project Library
    description: "The per-project configuration that makes a project usable by AI agents: AI Agent, Spec Drive, Connectors, Board and Safeguards."
    tags: [mvp, project, board, agents]
    timestamp: 2026-09-21
---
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
  allowlist.yaml      # per-project, per-action-type Safeguards allowlist
  guidelines/
    assistant.md      # Editable Talos Guidelines, per sub-function
    automator.md
    advisor.md        # present but inert until Advisor ships
    self-improver.md  # present but inert until Self-improver ships
  .gitignore          # ignores local/
  local/              # NEVER committed
    memories/         # local persistent memories — durable user data, not scratch
    spec-drive/       # Spec Drive Markdown the agent fetched — discardable, re-fetchable
    *.sqlite          # derived indexes and session cache — discardable, rebuildable
```

Everything under `.talos/` is **plain text**. A human can read and edit it without Talos, and any
agent can read it.

`local/` holds two kinds of thing and they are not equally disposable.
[Memories](Essential-Tools#local-persistent-memories) are **durable user data** that lives here
rather than one level up because committing a memory would push it off the machine, which
"[Memories never leave the machine](Essential-Tools#local-persistent-memories)" forbids — so `local/`
is never treated as safe to wipe. Everything else in it is derived: the
[Spec Drive index](#how-specs-are-retrieved), the memory index, and session cache, each rebuildable
from a source that still exists.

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

### The `agents.yaml` shape

`agents.yaml` is a mapping under a top-level `agents:` key, keyed by the agent name that
`project.yaml`'s own `agents:` list references. Each entry declares:

| Field | Required | Holds |
| --- | --- | --- |
| `adapter` | Yes | The name of a **registered** adapter, matched exactly. Talos ships `claude-code` and targets `gemini-cli`, `codex-cli`, and `ollama` per [the adapter table](Architecture-The-Orchestration-Boundary#agent-adapters); a [contributed adapter](Contributing#the-contract-you-implement) registers under its own name with no edit to Talos, so the set is what the build registered rather than a list on this page. The parser checks only that a name is present and carries it through verbatim; a name that resolves to nothing fails at resolution, naming the file, the value, and the registered names. See [decision 72](Decision-Log#engineering-decisions) |
| `mcpServers` | No, defaults to none | A sequence of `{name, command, args, env}` — the MCP servers this agent runs with |
| `allowedCLIs` | No, defaults to none | A sequence of CLI binary names this agent may invoke |
| `model` | No, defaults to none | The model the adapter runs this agent on, named verbatim. A **selection, never a credential** — a `keychain:` reference or a secret-shaped value is rejected the same way a secret `env` literal is, naming the field and not the value. Talos hands it to the CLI as a selection rather than calling any model itself. Absent, the choice is left to the CLI's own configuration. See [decision 91](Decision-Log#engineering-decisions), which supersedes [decision 90](Decision-Log#engineering-decisions) |

```yaml
agents:
  claude-code:
    adapter: claude-code
    model: opus-4-7
    mcpServers:
      - name: github
        command: npx
        args: ["-y", "@modelcontextprotocol/server-github"]
        env:
          GITHUB_TOKEN: keychain:github-pat
    allowedCLIs:
      - git
      - gh
```

When `model` is set, Talos — not only the user's machine configuration — is an author of what reaches
the model, the cost [decision 89](Decision-Log#engineering-decisions) stated when it deferred this and
[decision 90](Decision-Log#engineering-decisions) accepted when it adopted it. The selection takes
effect through the CLI's own `--model` flag, per [decision 91](Decision-Log#engineering-decisions):
the settings file's `model` key does not override the account default under `--setting-sources user`.

### Secret references, never secrets

Every `env` value under an MCP server is either an ordinary literal configuration value (`NODE_ENV:
production`) or a **Keychain reference** — `keychain:<name>`, resolved against a fixed Keychain
convention: service `"Talos"`, account `<ProjectIdentifier>:<name>` — scoped per project so one
project cannot read another's. See [decision 71](Decision-Log#engineering-decisions), which
supersedes [decision 69](Decision-Log#engineering-decisions).

A literal value is a validation error — never merely a warning — the moment either signal fires:

- **the key's own name** suggests it holds a credential: it contains `token`, `secret`, `password`,
  `credential`, `key`, or `auth`, case-insensitively; or
- **the value itself** is shaped like a secret: a recognized provider token prefix (for example
  `sk-`, `ghp_`) or a long, high-entropy run with no recognizable prefix.

The error names the offending key — never the value, so a real secret pasted by mistake is not
echoed back in the message that reports it.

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

### The `spec.yaml` shape

`spec.yaml` is a mapping with one top-level `specDrive` key, whose own `status` is either `absent`
or `present`:

```yaml
specDrive:
  status: absent
```

```yaml
specDrive:
  status: present
  locations:
    - provider: github-wiki
      url: https://github.com/<org>/<repo>/wiki
      syncRule: read-only
```

| Field | Required | Holds |
| --- | --- | --- |
| `status` | Yes | `absent` or `present`. A missing `specDrive` key, or a missing `status`, is a validation error — never read as absence, per [absence is a declared state](#when-a-project-has-no-spec-drive) |
| `locations` | Only when `status: present` | A non-empty sequence of Spec Drive locations. Declaring `locations` together with `status: absent` is a validation error, and an empty `locations` sequence under `status: present` is a validation error rather than being read as absence |

Each entry under `locations` declares one or more Spec Drive locations, per "Typed model for one
or more Spec Drive locations":

| Field | Required | Holds |
| --- | --- | --- |
| `provider` | Yes | One of the registered Spec Drive providers — `github-wiki` at MVP. An unrecognized name is a validation error listing the valid ones |
| `url` | Yes | A well-formed URL with a scheme, naming the location. A location that cannot be resolved this way is a validation error naming it |
| `syncRule` | Yes | `read-only` or `talos-may-edit`, per "Talos may edit the specs when the user decides it should" above |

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

### How specs are retrieved

> **Keyword and structural retrieval, performed by Talos over an index it builds itself. No
> embeddings, at MVP or after.**

An embedding is a model call, and
[the orchestration boundary](Architecture-The-Orchestration-Boundary) does not have a size exemption:
"[If a feature can only be built by Talos calling a model directly, that feature is out of
scope](Contributing#before-you-write-code-read-the-constraints)". One embedding for one page is that
call. Talos also holds [no model API key](MVP-Definition-of-Done#checklist) to make it with.

What the index holds, and it is all text the Spec Drive already publishes:

| | |
| --- | --- |
| **Structure** | Page titles, heading hierarchy, and anchors — the same anchors every SPEC link on this wiki already targets |
| **Content** | Full text, searchable by term and phrase |
| **Status** | Whether a page or section is **DRAFT**, so [proactive scaling toward planned work](#spec-drive) can find it |

**A DRAFT page or section is marked by the uppercase token `DRAFT` in a heading** — for example
`## Retention policy (DRAFT)` — which marks that section and every subsection under it as planned
rather than current, until a heading at the same or a higher level ends the scope. GitHub Wikis carry
no front-matter, so the marker rides on the heading hierarchy the index already captures, and a whole
page is marked DRAFT by marking its top heading. See
[decision 84](Decision-Log#foundational-decisions).

**The content is fetched by the connected agent, not by Talos.** Reading a remote wiki is
[the agent's work](Architecture-The-Orchestration-Boundary#division-of-responsibility), so Talos
makes no network call to build the index: a distinct agent run — on project setup and on explicit
refresh — retrieves the wiki through the agent's own MCP or CLI, and Talos indexes what comes back.
Because [a session's context is assembled before the agent runs](Architecture-The-Orchestration-Boundary#the-shared-session-model),
the index is built **out of band** and a session only ever *reads* it; a project whose agent cannot
reach the wiki has no Spec Drive context, [labeled where the output is read](Foundations-States-and-Feedback#missing-context-is-labeled-where-the-output-is-read),
exactly as a [declared-absent](#when-a-project-has-no-spec-drive) one does. See
[decision 83](Decision-Log#foundational-decisions).

**What the refresh run is, and what the agent is asked for.** The run enters
[the one session pipeline](Architecture-The-Orchestration-Boundary#the-shared-session-model) as an
[Assistant](Sub-function-Assistant) run whose intent Talos authors rather than the user typing it, so
context assembly, [the Safeguards gate](Safeguards-and-Autonomy#rules) on every mutating tool call, the
console, and the token accounting all apply to it unchanged. What it asks for is fixed: **write the Spec
Drive's Markdown unaltered into [`.talos/local/spec-drive/`](#where-it-lives)**, through the agent's own
CLI or MCP, and Talos indexes those files. The content is never requested as the agent's *answer* — a
model reproducing a document in its output retypes it, so the index would hold what the model wrote
rather than what the wiki says. See [decision 85](Decision-Log#foundational-decisions) and
[decision 86](Decision-Log#foundational-decisions).

**Nothing caps how much the builder indexes.** The requesting guideline's
[token ceiling](Talos-Guidelines#when-assembled-context-exceeds-the-ceiling) bounds what reaches a
prompt per turn and is the only bound; a page or byte cap at index time would be a number no page
states, and a builder that quietly indexed part of a Spec Drive would serve partial spec invisibly —
sections that were never candidates cannot be
[labeled where the output is read](Foundations-States-and-Feedback#missing-context-is-labeled-where-the-output-is-read).
What is owed instead is measurement against the
[active-memory budget](Vision-and-Principles#budgets-that-make-the-above-testable). See
[decision 87](Decision-Log#foundational-decisions).

The index lives in `.talos/local/` and is **derived** — never committed, and rebuildable from the
Spec Drive at any time, so a deleted index is a slower first query rather than lost data.

**Ranking is lexical, and that is a real limit rather than a temporary one.** A question phrased
unlike the spec's own wording retrieves less, and Talos does not paper over the gap by guessing
synonyms. What the retrieved set feeds is [context assembly](Talos-Guidelines#when-assembled-context-exceeds-the-ceiling),
where spec-drive is the **last** part dropped and a part that does not fit is
[labeled where the output is read](Foundations-States-and-Feedback#missing-context-is-labeled-where-the-output-is-read)
— so a thin retrieval is visible to the reader of the answer instead of silently shaping it.

**Delegating retrieval to the agent was rejected**, though it honors the boundary just as well and
would retrieve better. Talos would no longer know what entered the prompt, which leaves the
[drop order](Talos-Guidelines#where-the-order-is-declared) with nothing to order and the
[< 5% token-overhead budget](Vision-and-Principles#budgets-that-make-the-above-testable) with nothing
to measure — and that budget is a release gate.

---

## Connectors

Every connection Talos needs so the agent can change the software.

**Examples:** GitHub repo, monitoring tools, deployment tools, testing tools.

**Prefer MCP tools, then CLI** — CLI is a valid way to connect.

Any action against a system **not declared** in `connectors.yaml` is
[never allowlistable](Safeguards-and-Autonomy#what-is-never-allowlistable).

### The `connectors.yaml` shape

`connectors.yaml` is a mapping under a top-level `connectors:` key, keyed by the connector name.
Each entry declares:

| Field | Required | Holds |
| --- | --- | --- |
| `kind` | Yes | One of `repo`, `monitoring`, `deployment`, `testing` — the four kinds this page names by example above. An unrecognized name is a validation error listing the valid ones |
| `target` | Yes | A non-empty string naming the system — a repo URL, a monitoring dashboard, a deployment target, a CLI tool name |
| `reachedVia` | Yes | `mcp` or `cli` — prefer MCP where both exist, per "Prefer MCP tools, then CLI" above. An unrecognized value is a validation error listing `mcp` and `cli` |
| `env` | No, defaults to none | A mapping of environment values for this connection. Every value is either an ordinary literal or a Keychain reference, the same rule [`agents.yaml`'s `env` uses](#secret-references-never-secrets) |

```yaml
connectors:
  github-repo:
    kind: repo
    target: https://github.com/org/repo
    reachedVia: mcp
    env:
      GITHUB_TOKEN: keychain:github-pat
```

The parsed manifest exposes a pure lookup answering "is system X declared for this project?" — the
query the Safeguards gate depends on for
[`connector.undeclared`](Safeguards-and-Autonomy#the-action-type-taxonomy) classification. An
undeclared name is reported as undeclared; it is never inferred or auto-added.

---

## Board

A board where each task is organized according to the project's needs.

**Examples:** Jira, GitHub Projects.

Talos moves, creates, and handles board items according to the needs of each session.

`board.yaml` maps the provider's real columns to Talos's internal states, so **no
provider-specific assumptions leak into Talos core**. Swapping Jira for GitHub Projects is a
config change, not a code change.

**The connector is the agent's, not a Talos client.** The connected agent performs every board
read, create, and move through its own MCP/CLI; Talos holds no board API client, per
[decision 93](Decision-Log#foundational-decisions). Talos maps columns to internal states,
assembles board state into context **out of band** — the same shape as
[the Spec Drive index](#how-specs-are-retrieved) — and classifies and gates the agent's board tool
calls. The immediate pre-write re-read in
[§ When a human and Talos move the same item](#when-a-human-and-talos-move-the-same-item) is the
agent's, observed by Talos.

### The `board.yaml` shape

`board.yaml` is a mapping under a top-level `board:` key. It declares one provider and its
column mapping:

| Field | Required | Holds |
| --- | --- | --- |
| `provider` | Yes | One of the registered board providers — `jira` or `github-projects`, per "Examples: Jira, GitHub Projects" above. An unrecognized name is a validation error listing the valid ones |
| `columns` | No, defaults to none | A mapping of the provider's real column name to one of [the six canonical internal states](#the-canonical-internal-states). An unrecognized state is a validation error listing the six. A column absent from this mapping is unmapped — never inferred, never defaulted |

```yaml
board:
  provider: jira
  columns:
    "To Do": ready
    "In Progress": in-progress
    "Code Review": in-review
    "Done": done
```

```yaml
board:
  provider: github-projects
  columns:
    Backlog: backlog
    Todo: ready
    "In Progress": in-progress
    Done: done
```

The parsed manifest exposes a pure lookup answering "what internal state does this column map
to?" — a column with no entry resolves as unmapped, the same discipline
[`connectors.yaml`'s `isDeclared`](#connectors) uses for an undeclared system.

### The canonical internal states

> **Six states, and this set is the whole set: `backlog`, `ready`, `in-progress`, `in-review`,
> `done`, `blocked`.**

It is the same machine as [the dev cycle](Engineering-Standards#the-dev-cycle) —
`backlog → ready → in-progress → in-review → done`, with `blocked` reachable from any active state
and one backwards edge from `in-review` to `in-progress` ([decision 44](Decision-Log#process-decisions)).
Talos builds itself against this machine, so a second one here would be Talos holding two opinions
about what a task's life looks like.

| Rule | Why |
| --- | --- |
| **Every mapped provider column resolves to exactly one internal state** | A column resolving to two makes the state Talos reads depend on which branch looked |
| **Several provider columns may share one internal state** | Real boards split `in-progress` into "Doing" and "Code review"; collapsing them is the mapping's job |
| **A column with no counterpart is declared unmapped, never inferred** | Silence is how a provider-specific assumption gets back into Talos core, which is what the mapping exists to prevent. An item in an unmapped column is [a named missing part](Foundations-States-and-Feedback#missing-context-is-labeled-where-the-output-is-read), not a `backlog` item by default |
| **The names are a public contract** | They are written by hand in `.talos/board.yaml`, which is [versioned in the project repository](#where-it-lives) — so a shipped name is never reused for a different meaning and never renamed in place, the same discipline [decision 37](Decision-Log#foundational-decisions) applies to action types |

**The cost is stated rather than hidden: this is Talos's opinion of a workflow, and a project whose
workflow differs declares the remainder unmapped.** A four-state set was rejected for the opposite
cost — without `ready` and `in-review`, Talos cannot express "claimed but not started" or "awaiting a
reviewer", so [Automator](Sub-function-Automator) could not move an item to the state a finished
change actually reaches. An open, per-project set was rejected because it is the public contract
users map against, and there is nothing to map against when every project invents its own.

### When a human and Talos move the same item

A board is shared, so the state Talos read is not necessarily the state it is about to write over.

> **Talos detects a diverged item and asks. It never overwrites a change it did not read.**

Talos holds two values, and the pair is what makes a conflict nameable:

| | Where it comes from |
| --- | --- |
| **Expected** | The board state read when the session's [context was assembled](Architecture-The-Orchestration-Boundary#the-shared-session-model) — what Talos believes it is changing *from* |
| **Actual** | A [`board.read`](#board) performed when the write is gated — the out-of-band, Talos-authored run read back from disk ([decision 94](Decision-Log#foundational-decisions)), since Talos holds no board client. What is really there now |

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

**A re-read that cannot complete is the same blind spot, and the write proceeds.** When the
out-of-band `board.read` errors or writes no items, Talos has no actual state to compare, which is
indistinguishable from an unchanged board — so the check resolves as agreeing and the write proceeds
rather than being abandoned ([decision 95](Decision-Log#foundational-decisions)). This is the
opposite of the unpresentable-**prompt** case above, which abandons: there a divergence exists and
only the display failed, while here there is no divergence to show, and stopping every move whenever
the board is briefly unreachable would block legitimate work on absent data. The stated cost is that
a change made between assembly and a failed re-read is overwritten unseen — the same conflict the
race window cannot close, reached a different way.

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

### The `allowlist.yaml` shape

The [per-project, per-action-type allowlist](Safeguards-and-Autonomy#rules) that lets a write-tier
action pass the gate without a prompt. A separate file from `safeguards.md`, because the two differ
in what may write them: `safeguards.md` is edited by the user by hand, while `allowlist.yaml` is
edited by the Safeguards approval UI on the user's explicit choice — never by AI either way, per
[`config.allowlist.write`](Safeguards-and-Autonomy#refused--not-a-tier).

`allowlist.yaml` is a mapping with one top-level `allowlist:` key, holding a sequence of action-type
names exactly as [the taxonomy](Safeguards-and-Autonomy#the-action-type-taxonomy) spells them:

```yaml
allowlist:
  - file.write
  - git.commit
```

| Field | Required | Holds |
| --- | --- | --- |
| `allowlist` | No, defaults to none | A sequence of action-type name strings. A name absent from the taxonomy is a validation error; a name present but not write-tier — refused, read-tier, or irreversible-tier — is a validation error naming why it can never be allowlisted |

A missing file is an empty allowlist, not an error — a project with no file yet has denied every
write-tier action, which is deny-by-default rather than a defect to report. There is no field here
for a second project or a second file's worth of "every action type": the file itself, one per
project, is the scope — [decision 37](Decision-Log#foundational-decisions)'s exact-string-equality
rule leaves no room for a prefix, wildcard, or pattern entry to be written into it either.
