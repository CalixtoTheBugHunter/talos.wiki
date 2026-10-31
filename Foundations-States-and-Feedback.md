---
    type: Design Foundation
    title: "Foundations: States & Feedback"
    description: "The five states every surface owes, and the rule that every signal reports only what Talos actually knows."
    tags: [design, states, feedback]
    timestamp: 2026-08-11
---
# Foundations: States & Feedback

Every Talos surface owes five states, and every signal reports only what Talos actually knows.

Talos spends most of its time waiting on a process it does not control. The agent CLI decides when
it speaks, how long it thinks, and whether it fails, so what the screen shows while nothing is
happening is a primary design problem, not an edge case.

---

## The five states every surface owes

| State | What the surface shows |
| --- | --- |
| **Empty** | No data yet, legitimately — what will appear here, and the one action that starts it |
| **Loading** | Work in progress, determinate or indeterminate per [honest progress](#honest-progress) |
| **Ready** | The normal case: the data, and the actions available on it |
| **Failed** | What failed, where, and what state things are in now |
| **Denied** | The user said no — not a failure, per [denial is not failure](#denial-is-not-failure) |

A surface that ships without all five is **incomplete**: the missing state shows up in front of a
user, not in review. An empty state that looks broken sends the user hunting a nonexistent bug.

---

## First feedback under 100 ms

The [budgets](Vision-and-Principles#budgets-that-make-the-above-testable) set "Any UI interaction
to first feedback | < 100 ms", a release gate asserted by the `perf-budget` stage
([CI pipeline order](Engineering-Standards#ci-pipeline-order)). So **acknowledgement is separate
from completion**: every interaction acknowledges immediately and then shows progress, and nothing
waits for the work to finish before admitting it started. An interaction silent until it succeeds
looks like one that never arrived, so the user presses again.

---

## Honest progress

> **Talos never renders a progress figure it did not measure.**

- **Determinate progress** only when the total is known. Talos knows file counts and step counts;
  it does not know how long an agent will think.
- **Indeterminate work** shows activity plus the current step in words, never an invented number.
- **No fake progress**, and no animated bar that advances on a timer rather than on an event.
- **Elapsed time** is honest and always available for a running session — the one number Talos has.

An invented percentage is a claim about someone else's process, and
[deceptive design](Vision-and-Principles#talos-is-not-a-place-for-deceptive-design) is out of
bounds: "Talos never induces users into errors." A bar that lies makes the user wait, or give up,
at the wrong moment.

---

## Streaming is three states, not one

The [session console](Session-Console#what-it-is) shows "**Streaming agent output** as it happens"
and "**Tool calls** as the agent makes them". Those are not one activity.

| Console state | What the user learns |
| --- | --- |
| **Waiting for the first token** | The prompt is with the agent; the agent has not answered yet |
| **Streaming** | The agent is producing output now, and it is arriving |
| **Running a tool** | The agent is acting — which tool, against what target |

The user can tell whether the agent is thinking, talking, or acting. A single spinner collapses all
three, and a stuck session then looks identical to a working one.

---

## Denial is not failure

The [Safeguards rules](Safeguards-and-Autonomy#rules) are explicit: "**A denial is a normal
outcome.** The agent is told it was denied and continues; it never retries the same denied action
silently." [DoD](MVP-Definition-of-Done#checklist) item 5 requires "**a denial handled cleanly**" —
"saying *no* leaves the agent informed, the session alive, and nothing half-applied"
([notes](MVP-Definition-of-Done#notes-on-the-harder-criteria)).

- **Visually distinct from failure** — never an error treatment, never red, never an alert icon.
- **The session stays visibly alive**: the gate closes and the console keeps streaming.
- **Recorded as denied**, not as an error, everywhere outcomes appear.
- **The agent was told**, and the surface makes that clear.
- **Never color alone** — see [Foundations: Accessibility](Foundations-Accessibility).

A denial dressed as an error teaches the user that refusing is a mistake, and the tier system stops
working the moment refusing feels like breaking something.

---

## Errors

An error names **the operation, the target, and the resulting state**. Where the failure came from
the agent process, Talos **attributes it to the agent** and shows the agent's own output instead of
paraphrasing it. Never a raw error code alone, and never a dialog whose only action is dismissal
when a real next step exists. Talos does not explain someone else's failure in its own words: a
Talos-authored summary of an agent crash is a guess presented as a diagnosis. Wording is decided in
[Foundations: Content & Voice](Foundations-Content-and-Voice).

---

## Nothing polls

The budget "Idle CPU | ~0%, no polling timers"
([budgets](Vision-and-Principles#budgets-that-make-the-above-testable)) is a feedback constraint. A
live indicator updates from an **event** — a streamed token, a tool call, a session record — never
from a timer that wakes to check. A spinner that costs CPU while idle fails a release gate.

---

## Notifications

- Talos notifies when a **session needs the user** — an approval is pending — or when a **session
  ended** while Talos was not in front. Never for progress.
- Every notification **names the project and the session**, because a developer runs several.
- Notifications are **local only**, per
  [no telemetry](Technology-and-Distribution#no-telemetry): "Talos collects nothing about you and
  sends nothing anywhere."
- Activating one brings the main window forward — **reopening it first if it was closed** — selects
  the project and session it named, and reveals the pending prompt. See
  [what a notification reopens](App-Shell-and-Navigation#what-a-notification-reopens).

**An approval is never granted from a notification.** Approval happens at the gate, which
"**interrupts** the reply"
([the orchestration boundary](Architecture-The-Orchestration-Boundary#the-common-misreading)) and
where every prompt "states plainly **what will happen, where, and whether it can be undone.**" A
notification carries none of that, so it takes the user there rather than acting for them.

---

## Every gated decision leaves a visible trace

"Every gated decision is **logged** with the actor, the action, the tier, and the outcome"
([Safeguards rules](Safeguards-and-Autonomy#rules)). What was logged is **visible to the user, in
the session where it happened** — not only in a file. A record the user cannot reach is an audit
trail for someone else. Outcomes land on the [Monitor Screen](Essential-Tools#monitor-screen) via
[the shared session model](Architecture-The-Orchestration-Boundary#the-shared-session-model), where
cost is "an **estimate**, always labeled as such in the UI".

---

## Missing context is labeled where the output is read

Talos assembles context from the [Project Library](Project-Library), and a part of it can be
legitimately absent — a project with
[no Spec Drive](Project-Library#when-a-project-has-no-spec-drive) is the case the SPEC decides
explicitly. **Output produced without a declared context part says so, on the output itself**, and
the label names the part that was missing rather than describing the answer as degraded in general.

A project-level banner does not carry this. It is read once, on a screen the user leaves, and by the
second session it is furniture — while the answer that is actually missing an input looks exactly
like one that is not. The user cannot weigh an answer whose absent input is invisible, and
presenting it as complete is [deceptive design](Vision-and-Principles#talos-is-not-a-place-for-deceptive-design):
"Talos never induces users into errors." This is [honest progress](#honest-progress) applied to
content rather than to time — the same rule that forbids a measured-looking number Talos never
measured.

---

## What each state answers to

| State | Answers to |
| --- | --- |
| **Empty** | The [accessibility gate](Essential-Tools#accessibility) — VoiceOver reads it and its action |
| **Loading** | `perf-budget` — first feedback under 100 ms, and no polling timers while idle |
| **Ready** | `perf-budget` — 120 fps on ProMotion during Liquid Glass animation |
| **Failed** | [DoD](MVP-Definition-of-Done#checklist) item 7 — the outcome reaches the Monitor Screen |
| **Denied** | [DoD](MVP-Definition-of-Done#checklist) item 5 — "a denial handled cleanly" |

Every row is a check, not a review opinion. That is the point of writing the states down.
