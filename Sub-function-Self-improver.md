---
    type: Sub-function
    title: "Sub-function: Self-improver"
    description: "The Self-improver sub-function (post-MVP): runs on a schedule and tunes Talos to be more effective and cheaper."
    tags: [post-mvp, sub-function, guidelines]
    timestamp: 2026-08-07
---
# Sub-function: Self-improver

# 🔜 Coming soon

**Status: POST-MVP.** In v1.0 the Self-improver UI surface exists and is visibly marked
"Coming soon".

---

| | |
| --- | --- |
| **How to activate** | Automatic schedule; sends notifications to the user |

## How it works

Self-improver analyzes the [Editable Talos Guidelines](Talos-Guidelines#editable-talos-guidelines)
against AI history, memories, and the [Project Library](Project-Library), and suggests how to make
the sub-functions:

- more **effective**
- **cheaper in tokens**
- more **performant** for that project's needs
- more **scalable**

Changes apply **only after user approval**.

It also looks for **very small Project Library changes that would have outsized impact**, and asks
for approval on those too.

This is the sub-function that makes Talos worth keeping. Every project uses Talos differently, and
Self-improver is how the guidelines converge on what actually works for *your* project instead of
staying at whatever the defaults shipped as.

---

## ⚠️ Hard limits on AI self-modification

An AI that can rewrite its own rules needs those limits stated explicitly.

**Self-improver MAY propose changes to:**
- Editable Talos Guidelines
- Project Library content

**Self-improver may NEVER modify:**
- [Safeguards](Project-Library#safeguards)
- [Root Talos Guidelines](Talos-Guidelines#root-talos-guidelines)
- Allowlists
- **Its own permission tier**

Additional protections:

- Every self-improvement is a **reviewable diff** the user approves before it applies.
- Guidelines are **versioned in git**, so any change can be reverted in one step.

This closes the loop that would otherwise undermine the whole [safeguard layer](Safeguards-and-Autonomy):
an AI that can widen its own permissions has no permissions.

---

## What the MVP must deliver

- The **UI surface exists** and is visibly marked "Coming soon".
- The **proposal and approval data model** is in place.
- Guidelines are already git-versioned in `.talos/guidelines/`, so the diff-review mechanism is
  free.
- The [Monitor Screen](Essential-Tools#monitor-screen) collects token, cost, duration, and
  success-rate data **from day one** — this is the dataset Self-improver will tune against, which
  is why it must be collected before Self-improver exists.

## Guidelines

`.talos/guidelines/self-improver.md` is **present but inert** until Self-improver ships.
