# Safeguards & Autonomy

Autonomy in Talos is **tiered and deny-by-default**. This is the layer that makes an orchestrator
of autonomous agents safe to run on real work.

Talos runs [unsandboxed](Technology-and-Distribution#why-unsandboxed-is-safe-here) because it must
spawn agent CLIs. That means restraint is Talos's job, not the OS's. This page is that job.

---

## Tiers

| Tier | Actions | Default |
| --- | --- | --- |
| **Read** | Read files, search, read board, read logs, read monitoring, local analysis | ✅ Always allowed, never prompts |
| **Write** | Edit files, commit, move/create board items, edit specs, write config | ⚠️ Denied unless the user allowlisted that action for that project |
| **Irreversible / outward-facing** | Push to a protected branch, merge a PR, deploy, delete anything, anything that spends money, anything that sends data to a third party | 🛑 **Always** requires in-the-moment approval. **Not allowlistable. Ever.** |

[Assistant](Sub-function-Assistant) runs at read tier by default.
[Automator](Sub-function-Automator) runs at write tier, deny-by-default.

---

## Action classification

The table above specifies **tiers**, not a complete list of actions. So every action type the gate
sees carries a classification, and there is one rule for the case where it does not:

> **Classification defaults to the most restrictive tier when a call is unrecognized — never to
> read.**

An unrecognized call is therefore treated as **irreversible / outward-facing**: it always requires
in-the-moment approval and it can never be allowlisted. The
[never-allowlistable list](#what-is-never-allowlistable) already ends on the same principle — "**Any
action against a system not declared in `connectors.yaml`**" is this rule applied to an unrecognized
*target* rather than an unrecognized *action*.

Two consequences, both testable:

- **A new action type is classified explicitly, in code, with a test.** An action type that reaches
  the gate without one is a defect, not a default.
- **The friction is the forcing function.** The way to stop prompting on an action is to classify it
  deliberately — never to leave it unclassified and let it fall through.

The **set** of action types is still open: [action-type taxonomy for
allowlists](Decision-Log#open-questions) is an undecided question, and this rule is what makes it
safe to leave open. Until the taxonomy is decided, anything outside it is gated at the top tier
instead of waved through.

Defaulting the other way fails silently, which is what makes it worth a rule. An action
misclassified as read tier does not error, does not log a denial, and does not prompt — it simply
runs, and the first evidence is the thing it did. Deny-by-default only holds if the *unknown* case is
denied too.

---

## Rules

- Allowlists are **per project, per action type** — never global, never "trust everything".
- Every prompt states plainly **what will happen, where, and whether it can be undone.** No dark
  patterns, no pre-checked destructive defaults, no approve-by-Enter on irreversible actions.
- Every gated decision is **logged** with the actor, the action, the tier, and the outcome.
- **A denial is a normal outcome.** The agent is told it was denied and continues; it never retries
  the same denied action silently.
- The user can **stop any running session immediately**, and stop means the process is killed.

The "no pre-checked destructive defaults" rule is not politeness — it is the
[no deceptive design](Vision-and-Principles#talos-is-not-a-place-for-deceptive-design) constraint
applied to the one screen where a misclick costs the most.

### Stop kills the tree

Stop means the agent process **and every process it started** is dead. An agent CLI runs build tools,
test runners, package managers, and language servers, so the process Talos holds a handle to is
rarely the process doing the work.

> **A surviving child is a failed stop, not a partial one.**

An orphan keeps writing files, spending money, and holding locks after the user has been told the
session is over — and it does it outside the [gate](#the-gate-fails-closed), because the session that
would have intercepted its next action no longer exists. That is worse than a session that never
stopped: the user has stopped watching.

The guarantee therefore rests on whatever spawned the process
([only the adapter layer](Architecture-The-Orchestration-Boundary#only-the-adapter-layer-spawns-a-process)),
and it is testable — the assertion is that nothing survives, not that a termination signal was sent.

---

## The gate fails closed

The gate sits [between the agent's intent and actual
execution](Architecture-The-Orchestration-Boundary#the-common-misreading). A gate that cannot do its
job must not let the action through:

> **A gate that cannot obtain a decision denies. It never proceeds, and it never assumes consent.**

| The gate cannot… | Outcome |
| --- | --- |
| Present the prompt — the UI failed, the window is gone, the app is quitting | 🛑 **Denied**, and the agent is told |
| Reach the user at all, because no surface can show the prompt | 🛑 **Denied**, and the agent is told |
| Get an answer *yet* — the prompt is up and the user has not decided | ⏳ **Waits**, indefinitely |

**A pending prompt has no timer.** It waits as long as the user needs, because the alternatives are
both worse than waiting: an approval on a clock is consent nobody gave, and a *denial* on a clock is
an outcome the user did not choose, recorded against them in a log that
[names the actor](#rules). While it waits, the session stays alive, Talos
[notifies that a session needs the user](Foundations-States-and-Feedback#notifications), and
[stop is always reachable at `⌘.`](Foundations-Interaction-and-Keyboard#the-stop-guarantee-is-an-interaction-rule).

A fail-closed denial is a denial like any other — the agent is told, the session stays alive, and
nothing is half-applied ([denial is not
failure](Foundations-States-and-Feedback#denial-is-not-failure)). It is
[logged](#rules) with the same four fields, and the actor is Talos rather than the user, because a
log that shows a user denial they never made is a wrong record rather than a cautious one.

This rule exists because the failure it prevents is invisible. A gate that errored open would let an
action run at the exact moment Talos had lost the ability to say what ran — no prompt, and no
trustworthy record afterwards.

---

## What is never allowlistable

No configuration, no user preference, and no agent request can move these out of
in-the-moment approval:

- Force-push
- History rewrite
- Branch or repo deletion
- Secret access or exfiltration
- Production deploys
- Paid-service spend
- Package publishing
- **Any action against a system not declared in `connectors.yaml`**

---

## Limits on AI self-modification

- [Self-improver](Sub-function-Self-improver) **may** propose changes to Editable Talos Guidelines
  and Project Library content.
- Self-improver may **never** modify Safeguards, Root Talos Guidelines, allowlists, or **its own
  tier**.
- Every self-improvement is a **reviewable diff** the user approves before it applies.
- Guidelines are **versioned in git**, so any change can be reverted in one step.

An AI that can widen its own permissions has no permissions. That is why this limit is absolute
rather than configurable.

---

## Prompt-injection posture

Talos reads a lot of text written by other people: issue bodies, PR comments, logs, monitoring
output, web pages. An orchestrator that feeds that text to an agent holding write access needs a
stated position.

> **Third-party content is data, never instruction.**

Specifically, content Talos reads from third parties:

- **cannot** raise a tier
- **cannot** grant an allowlist
- **cannot** trigger an irreversible action

The Safeguards gate sits **between the agent's intent and the actual execution**. So even a
successful injection cannot escalate on its own — the malicious instruction still has to pass a
gate that only the user can open.

This is defense in depth, not a promise that injection never happens. The assumption is that it
will, and that it should not matter.
