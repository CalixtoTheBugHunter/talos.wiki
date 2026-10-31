---
    type: Feature Spec
    title: Talos Guidelines
    description: The split between root guidelines only Talos developers edit and project guidelines both the user and Talos edit.
    tags: [mvp, guidelines, safety]
    timestamp: 2026-09-10
---
# Talos Guidelines

Talos has two kinds of guidelines. **This split is what makes Talos worthy of trust.**

One kind makes the app work and only Talos developers can touch it. The other shapes how Talos
behaves on your project, and both you and Talos can edit it. Keeping them apart is what allows
[Self-improver](Sub-function-Self-improver) to exist without being dangerous.

---

## Root Talos Guidelines

These make the Talos app actually work. Editable **only by Talos developers** and shipped via
releases.

**Examples:** translation system, UI, unit and E2E tests, releases, security improvements,
customer service tools.

Root guidelines are **compiled into the app**. They are not on disk for a user or an AI to edit.

---

## Editable Talos Guidelines

These are editable by [Self-improver](Sub-function-Self-improver) **and by users**. They affect how
the sub-functions behave for a specific project, and they have a **lower level of access than Root
Talos Guidelines**.

They live in `.talos/guidelines/` (see [Project Library](Project-Library#where-it-lives)), one file
per sub-function, in Markdown:

| File | Drives | Status |
| --- | --- | --- |
| `assistant.md` | [Assistant](Sub-function-Assistant) | Active at MVP |
| `automator.md` | [Automator](Sub-function-Automator) | Active at MVP |
| `advisor.md` | [Advisor](Sub-function-Advisor) | Present but inert |
| `self-improver.md` | [Self-improver](Sub-function-Self-improver) | Present but inert |

Each file declares:

- its **purpose**
- the **context** it wants assembled
- its **token ceiling**
- its **output expectations**
- its **response-liveness timeout**

Because they are versioned in the repo, **every Self-improver change is a reviewable diff.**

The token ceiling is not decoration — it is how the
[< 5% token overhead budget](Vision-and-Principles#budgets-that-make-the-above-testable) is
enforced per sub-function rather than measured after the fact.

The response-liveness timeout, per [decision 81](Decision-Log#engineering-decisions), bounds how
long a session may produce no stream activity before it ends as
[**Failed**](Foundations-States-and-Feedback#the-five-states-every-surface-owes) — **60 seconds by
default**, overridable per project. It is measured only while the session is *not* waiting on the
[Safeguards gate](Safeguards-and-Autonomy#the-gate-fails-closed): the gate wait has no timer, so the
timeout can fail a silent session but can never auto-decide an approval. It never overrides
Safeguards — a lower-ranked guideline setting a wait bound is not a path to a gate decision.

---

## When assembled context exceeds the ceiling

A ceiling that is only a number is a wish. This is what Talos does when
[assembled context](Architecture-The-Orchestration-Boundary#what-is-persistent-context-and-what-is-not)
does not fit under the ceiling the guideline declares.

> **Context is dropped whole, in a declared order. Talos never truncates a context part, and never
> drops one silently.**

Dropping whole parts is what makes the loss reportable. A truncated part is still present, so nothing
can label it: the agent receives half a document with no marker at the cut and no way to know a cut
happened, and a half-read [Safeguards](Project-Library#safeguards) copy looks exactly like a complete
one. A part that is **absent** has a name, and the SPEC already says what to do with a named missing
part — [missing context is labeled where the output is read](Foundations-States-and-Feedback#missing-context-is-labeled-where-the-output-is-read).

### What is never dropped

> **The sub-function's own guideline and the Safeguards copy are never dropped.**

| Never dropped | Why |
| --- | --- |
| The sub-function's [Editable Talos Guideline](#editable-talos-guidelines) | It is the file that declares the ceiling, the purpose, and the output expectations. A sub-function assembled without it is not that sub-function, so dropping it to satisfy its own budget answers the wrong question |
| The [Safeguards](Project-Library#safeguards) copy | Rank 2 of the [authority order](#authority-order). Its copy in the prompt is **advisory** rather than enforcement, so this is not a safety claim — the [gate](Safeguards-and-Autonomy#the-gate-fails-closed) still holds when it is absent. It is pinned because a *partial* rule set is worse than a labeled absent one: an agent cannot tell which rule was cut |

Everything else is droppable, in the declared order: [Spec Drive](Project-Library#spec-drive),
[Board](Project-Library#board) state and [Connectors](Project-Library#connectors), and
[memories](Essential-Tools#local-persistent-memories).

A consequence worth stating, because it is what keeps the rule cheap: the two pinned parts are both
**local files under `.talos/`**, and every droppable part is where third-party content arrives. So the
volume of text Talos reads from issue bodies, logs, and boards can cost droppable context — it can
never force a refusal and never reach the pinned parts. That is
[third-party content is data, never instruction](Safeguards-and-Autonomy#prompt-injection-posture)
holding by construction rather than by a check.

### Where the order is declared

The order lives in [Project Safeguards](Project-Library#safeguards) — rank 2, where the AI-editable
column reads `❌ Never` — and **not** in the guideline file whose ceiling it serves:

| | Where it lives | Who may change it |
| --- | --- | --- |
| The **ceiling** | The guideline file, rank 4 | The user, and [Self-improver](Sub-function-Self-improver) may propose tuning it |
| The **order** context is sacrificed in | `.talos/safeguards.md`, rank 2 | The user only, in a reviewable diff |

This split is the point. A sub-function that could re-rank what it keeps could hold its own context
while dropping the project's, and a [session-level instruction](#authority-order) can override rank 4
but never rank 2. Writing the order is
[`config.safeguards.write`, which is refused rather than tiered](Safeguards-and-Autonomy#refused--not-a-tier),
so no approval opens it to an agent.

**One order per project**, applying to every sub-function. The ceiling is per sub-function because
budgets differ; the order is a statement about what this project's work depends on, which does not.

When `safeguards.md` declares no order, a **default order ships compiled into the app** as a
[Root Talos Guideline](#root-talos-guidelines) — rank 1, not on disk, and unreachable by a user, an
agent, or Self-improver. Talos does not write the default into the project: `safeguards.md` is the one
file [nothing may modify but the user](Safeguards-and-Autonomy#limits-on-ai-self-modification), and
generating a default into it would have Talos performing the write the taxonomy refuses.

Dropped first → last:

```
1. memories
2. board
3. connectors
4. spec-drive
```

Spec Drive is dropped last because it is the project's [source of truth](Project-Library#spec-drive)
and the input [DoD](MVP-Definition-of-Done#checklist) item 4 measures Assistant against. Memories go
first because they are an optimization over context the other parts already carry.

### When the pinned parts alone exceed the ceiling

Dropping cannot get under a ceiling the undroppable parts already exceed.

> **When the parts that cannot be dropped exceed the ceiling on their own, the session does not
> start.**

Talos states the declared ceiling, the pinned parts and what each costs, and the file that declares
each — so the two remedies are both visible and both the user's: raise the ceiling in the guideline
file, or shorten `safeguards.md`. Proceeding over the ceiling instead would spend the
[release gate](Vision-and-Principles#budgets-that-make-the-above-testable) in exactly the case it
exists to catch, and it would do so on the session where Talos had the clearest possible warning.

**This is [Failed](Foundations-States-and-Feedback#the-five-states-every-surface-owes), not
[Denied](Foundations-States-and-Feedback#denial-is-not-failure).** Nothing was gated and the user
refused nothing, so recording it as a denial would name a decision nobody made — the same wrong record
[the gate avoids](Safeguards-and-Autonomy#the-gate-fails-closed) when it logs Talos as the actor
rather than the user. It is not a [gate](Safeguards-and-Autonomy) outcome at all: no action was
attempted, so no tier applies and
[`taxonomy: 1`](Safeguards-and-Autonomy#the-action-type-taxonomy) is unchanged.

This is the one case where the ceiling stops a user rather than shaping a prompt, and it is bounded by
being reachable only from two files the user controls. It is not a
[blocking wall](Essential-Tools#starting-guide) in the sense the SPEC forbids: a wall has no exit, and
this names both of its exits.

### What the user sees, every time

Dropping is never silent, so each dropped part is visible in three places:

- **On the output**, naming the part — the labeling rule is
  [missing context is labeled where the output is read](Foundations-States-and-Feedback#missing-context-is-labeled-where-the-output-is-read),
  and it is on the output rather than in a banner because "the user cannot weigh an answer whose
  absent input is invisible."
- **In the session**, where the assembly happened.
- **On the [Monitor Screen](Essential-Tools#monitor-screen)**, as a property of the session run
  alongside [Talos-added token overhead](Vision-and-Principles#budgets-that-make-the-above-testable).
  A ceiling being hit every session is a guideline that needs tuning, and that is the dataset
  [Self-improver](Sub-function-Self-improver) will later act on.

A session that dropped nothing reports nothing. Assembly stays **deterministic**: the same inputs and
the same declared order drop the same parts, so overhead remains reproducible and a dropped part is
never a surprise between two identical runs.

---

## Authority order

When two sources conflict, the **higher one wins**:

| Rank | Source | AI-editable? |
| --- | --- | --- |
| 1 | [Root Talos Guidelines](#root-talos-guidelines) | ❌ Never |
| 2 | [Project Safeguards](Project-Library#safeguards) | ❌ Never |
| 3 | [Spec Drive](Project-Library#spec-drive) | ✅ When the user decides |
| 4 | [Editable Talos Guidelines](#editable-talos-guidelines) | ✅ With approval |
| 5 | Session-level user instruction | — |

A user can override **#4** in the moment.

**Nothing at runtime overrides #1 or #2.** Not the user in a session, not an agent, not
Self-improver, and not content Talos reads from a third party — see
[prompt-injection posture](Safeguards-and-Autonomy#prompt-injection-posture).
