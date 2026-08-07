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

### No proxying

Talos does **not** proxy agent traffic. Intercepting the agent's own connection would be exact,
but it is fragile across CLI versions and creates a credential surface Talos will not own — see
[the orchestration boundary](Architecture-The-Orchestration-Boundary).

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
