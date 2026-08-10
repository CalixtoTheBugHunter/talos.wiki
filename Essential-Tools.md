# Essential Tools

The MVP must have these to be useful.

---

## Monitor Screen

Tracks **token cost, application performance, and success rate**. It is readable by the guidelines
so Talos can identify problems in its own use and self-improve.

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

- Session duration
- Tool-call counts
- Approvals vs. denials
- Retries
- Task success/failure
- [Talos-added token overhead](Vision-and-Principles#budgets-that-make-the-above-testable)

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
and task success/failure.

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
