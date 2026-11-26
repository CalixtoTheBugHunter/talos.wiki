---
    type: Feature Spec
    title: Essential Tools
    description: "The tools the MVP must have to be useful, including the Monitor Screen, the Starting Guide and the accessibility gate."
    tags: [mvp, monitor, accessibility]
    timestamp: 2026-10-01
---
# Essential Tools

The MVP must have these to be useful.

---

## Monitor Screen

Tracks **token cost, application performance, and success rate**. It is readable by the guidelines
so Talos can identify problems in its own use and self-improve ([decision 105](Decision-Log#engineering-decisions)).

### How cost is measured

Because agents run as CLIs on the user's own subscriptions, **there is no billing API to read.**

Talos measures cost by **parsing each agent's own session output and logs** for token counts and
model names, then mapping them against **public price tables shipped with the app**. Records are
stored locally in SQLite.

The parsing happens **inside the agent adapter**, which reports
[tokens as structured data](Architecture-The-Orchestration-Boundary#the-adapter-reports-tokens-as-structured-data).
The Monitor knows counts and model names; it never knows a log format. Otherwise every new agent
would be a change to the Monitor, and
[adding an agent means writing one adapter](Architecture-The-Orchestration-Boundary#agent-adapters).

| Metric | Accuracy |
| --- | --- |
| **Token counts** | Accurate — reported by the agent itself |
| **Cost** | An **estimate**, always labeled as such in the UI — **never presented as a bill** |

Also tracked:

- Session duration — the elapsed time **excluding what the session spent awaiting a user decision —
  at [the gate](Safeguards-and-Autonomy#the-gate-fails-closed), or at a
  [board-conflict prompt](Project-Library#when-a-human-and-talos-move-the-same-item)**, since that
  wait is the user's, not the agent's work
  ([decision 101](Decision-Log#engineering-decisions), [decision 103](Decision-Log#engineering-decisions))
- Tool-call counts
- Approvals vs. denials
- Retries
- [Task outcome](#how-task-outcome-is-classified)
- [Talos-added token overhead](Vision-and-Principles#budgets-that-make-the-above-testable)

### How task outcome is classified

> **Outcome is inferred from the session's end state, typed, and recorded for every session. Talos
> never asks the agent whether it succeeded.**

The rate is **`Succeeded ÷ (Succeeded + Failed)`** — both outcomes are in the denominator, and the two
below it are in neither. Four values, and the first two are already
[two of the five states](Foundations-States-and-Feedback#the-five-states-every-surface-owes) every
surface owes:

| Outcome | The end state that produces it | In the success rate? |
| --- | --- | --- |
| **Succeeded** | The agent process exited normally and nothing above applies | Yes — numerator |
| **Failed** | The agent exited abnormally, or Talos could not run it. [Attributed to the agent](Foundations-States-and-Feedback#errors), with the agent's own output shown rather than paraphrased | Yes — denominator only |
| **Denied** | The session ended because [the gate](Safeguards-and-Autonomy#the-gate-fails-closed) denied and the work could not continue | **No** |
| **Stopped** | The user stopped it — [`⌘.`](Foundations-Interaction-and-Keyboard#the-stop-guarantee-is-an-interaction-rule) — or quit. The session is still [recorded and resumable](Session-Console) | **No** |

**`Succeeded` means the agent exited cleanly, not that the task was right.** The label is stated in
those terms wherever it is read, because a clean exit on wrong work would otherwise be presented as a
verified success — [honest progress](Foundations-States-and-Feedback#honest-progress) applied to an
outcome. Talos observes a process, and no observer of a process can grade the work inside it.

**`Denied` and `Stopped` are excluded from the rate, and the exclusion is counted where the figure
appears.** "[Denial is not failure](Foundations-States-and-Feedback#denial-is-not-failure)" —
"**Recorded as denied**, not as an error, everywhere outcomes appear" — so counting a denial against a
success rate would make the tier system look like a source of failures and teach the user that
refusing is a mistake. A stop is the user's own act. Silent exclusion is the failure mode, the same
one [§ When the log format changes](#when-the-log-format-changes) names for token coverage: a rate
computed over an unstated subset reads as a rate over everything.

**Asking the agent was rejected, and not on quality grounds.** An agent-reported verdict is a
**seventh** [adapter capability](Architecture-The-Orchestration-Boundary#agent-adapters), and the six
are the whole set — so it would change what every adapter contributor owes, for a verdict the agent
grades about itself. **User-marking was rejected as the primary rule** because a rate whose input is
optional is a rate over whoever bothered; nothing here forbids adding correction later, and until it
is decided the recorded outcome is the inferred one.

### When the log format changes

The parse depends on another tool's output format, and that format
[changes on that CLI's release schedule, not Talos's](Architecture-The-Orchestration-Boundary#the-adapter-reports-tokens-as-structured-data).
So drift is a certainty rather than a risk, and what it does is decided here.

**A token count Talos cannot parse is absent and named. It is never repaired, inferred, or shown as
zero.** Token counts are "Accurate — reported by the agent itself", so a count Talos reconstructed is
Talos's number wearing the agent's label — and every figure derived from it, cost first, inherits the
error while still reading as an estimate of something measured. This is
[honest progress](Foundations-States-and-Feedback#honest-progress) applied to a count: "Talos never
renders a progress figure it did not measure."

**The session still runs.** A failed parse is the Monitor losing an input, not the agent losing the
right to work. Talos [connects to an existing agent](Vision-and-Principles#talos-is-not-an-ai) and
"how to report token usage" is one adapter capability among
[six](Architecture-The-Orchestration-Boundary#agent-adapters), never a precondition of the others —
so letting an observer veto the session would invert what Talos is. Everything not derived from the
parse is unaffected and still recorded: duration, tool-call counts, approvals vs. denials, retries,
and [task outcome](#how-task-outcome-is-classified).

**The absence is labeled in two places, because they answer different questions.**

| Where | What it says | Why it is not enough alone |
| --- | --- | --- |
| **On every affected number, wherever it is read** | The figure is unavailable, and the reason | Without it, a session with no token record is indistinguishable from a cheap one |
| **One persistent banner on the Monitor**, while unresolved | The agent, the version the parse stopped working at, and how many sessions are affected | Without it, a user seeing one odd session cannot learn it is a version-wide break |

The per-number label is the rule the SPEC already chose for a context part that is legitimately
absent — [missing context is labeled where the output is read](Foundations-States-and-Feedback#missing-context-is-labeled-where-the-output-is-read),
where a project-level banner is rejected because "it is read once, on a screen the user leaves, and by
the second session it is furniture." The banner here is additive to that label and never a
replacement for it. The wording of both belongs to
[Content & Voice § Cost copy](Foundations-Content-and-Voice#cost-copy).

A drifted parse is a **Failed** state on the affected figure, not a
[**Denied**](Foundations-States-and-Feedback#denial-is-not-failure) one: nothing was gated and the
user refused nothing. Per [§ Errors](Foundations-States-and-Feedback#errors) the failure is
attributed to the agent's format rather than described as a Talos malfunction.

**An unmeasurable session is excluded from the
[token-overhead budget](Vision-and-Principles#budgets-that-make-the-above-testable), and the exclusion
is counted where the figure appears.** Overhead is a ratio of tokens, so a session with no token count
supplies no denominator and cannot contribute one. Excluding it silently is the failure mode: the
release gate would then read green while saying nothing about how much it was measured over, which is
an unmeasured number presented as measured. So the figure carries its coverage — how many sessions it
was computed from, and how many were excluded.

### How token overhead is computed

Per [decision 102](Decision-Log#engineering-decisions), the [< 5% budget](Vision-and-Principles#budgets-that-make-the-above-testable)
is measured as a ratio of tokens, and this section is the one place the method is written down.

| | |
| --- | --- |
| **Numerator** | The tokens Talos injected into the prompt, **estimated locally** — Talos sees what it injected but not how the agent's tokenizer counts it. It is the sum of the parts assembled: the sub-function's guideline, the Safeguards copy, Spec Drive, connectors, board state, and memories, plus the framing that marks droppable parts as data |
| **Denominator** | The session's **total tokens as reported by the agent**: input, output, cache creation, and cache read — everything the agent reports for the session |
| **Per session** | `injected ÷ session tokens` |
| **Aggregate** | `Σ injected ÷ Σ session tokens` across measured sessions — pooled, never a mean of per-session ratios |
| **Resumed turn** | Talos injects nothing, so it adds `0` to the numerator and its tokens to the denominator |

**Attribution.** The numerator is recorded per source, not only in total, so a regression is diagnosable:
the Monitor can say which part grew rather than only that the figure did.

**Coverage.** A session whose agent reported no token count is
[excluded](#when-the-log-format-changes), and every figure — per session and aggregate — states how many
sessions it was computed from and how many were excluded.

**The estimate is labeled.** The ratio mixes an estimated numerator with an exact denominator, so it is
shown as an estimate wherever it appears, the same rule as
[cost](#how-cost-is-measured).

**The flag.** A figure at or above 5% is flagged on the Monitor in words and with a symbol, never by
colour alone, per [Never by color alone](Foundations-Accessibility#never-by-color-alone).

### No proxying

Talos does **not** proxy agent traffic. Intercepting the agent's own connection would be exact,
but it is fragile across CLI versions and creates a credential surface Talos will not own — see
[the orchestration boundary](Architecture-The-Orchestration-Boundary).

**Drift is not a reason to revisit this.** An exact number is precisely what proxying offers, so it is
the fix that will be proposed the first time the parse breaks — and the objection above is unchanged
by the parse having broken. A labeled absent count is the answer; interception is not.

### Why this ships at MVP

This is the dataset [Self-improver](Sub-function-Self-improver) will later tune against. It must be
collected **from day one**, even though Self-improver ships later. A self-improvement system with
no history to learn from is guesswork.

---

## Starting Guide

A **gamified initial view** that shows how to use Talos and communicates the value of Talos in
software development.

**Skippable at any time**, and **re-openable later** — never a blocking wall. A tutorial you cannot
escape is [deceptive design](Vision-and-Principles#talos-is-not-a-place-for-deceptive-design).

---

## Chat History Management

Browse, search, resume, export, and delete sessions.

**Deletion is real deletion**, including the associated token records. Nothing is soft-deleted and
kept around.

---

## Local Persistent Memories

Memories are:

- stored **locally**
- **human-readable**
- always **inspectable and deletable** by the user

Memories **never leave the machine** except as part of a prompt the user's own agent sends.

### The store is files; SQLite is only an index

> **One plain-text Markdown file per memory under `.talos/local/memories/` is the store. SQLite holds
> a derived full-text index and nothing that is not also in a file.**

The three properties above are properties of the **store**, not features layered over it:

| Property | What files make of it |
| --- | --- |
| **Human-readable** | The file *is* the memory. A user reads and edits it with any editor, with Talos closed and uninstalled |
| **Inspectable** | `ls` and `cat` — no query, no tool, and no export step between the user and their own data |
| **Deletable** | "[Deletion is real deletion](#chat-history-management)" becomes a file delete, which the user can perform and verify themselves. Nothing is soft-deleted, because there is no row to flag |

**The index is discardable.** Deleting it costs a rebuild, never a memory. This is what keeps
search from turning into a second source of truth: when a file and the index disagree, the file wins
and the index is stale — the same relationship [the wiki has with the code](Contributing).

They live under `.talos/local/` rather than in `.talos/` proper because
[`.talos/` is versioned in the project repository](Project-Library#where-it-lives), and a commit that
is pushed is a memory leaving the machine. They do not live in the
[app's own database](Decision-Log#engineering-decisions) because memories are per project while that
database is per install.

**SQLite-canonical with an export command was rejected.** It is faster to search and it makes
"human-readable" a feature that can be broken by a bug, be missing at the moment a user wants it, or
lag the store it exports — where a file cannot be unreadable while it exists. The cost of choosing
files is stated: **search is over a rebuildable index rather than the store**, so a corrupt index
degrades search until it is rebuilt.

---

## Accessibility

Accessibility is a **release gate, not a backlog item.**

- Dark/Light mode
- Text-size editing
- Full **VoiceOver** labeling
- Complete **keyboard navigation** with no mouse-only paths
- **Reduce Motion** and **Reduce Transparency** honored — Liquid Glass degrades to solid surfaces
- Contrast meeting **WCAG 2.2 AA** in both modes

Reduce Transparency deserves emphasis: Liquid Glass is the visual identity of Talos, and it must
still be fully usable with that identity switched off.
