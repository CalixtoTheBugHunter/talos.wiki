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
