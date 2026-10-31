---
    type: Feature Spec
    title: Session Console
    description: "The built-in agent session console: streaming agent output and tool calls, not a shell."
    tags: [mvp, console, sessions]
    timestamp: 2026-09-23
---
# Session Console

The "built-in terminal" in Talos is an **agent session console, not a shell.**

---

## What it is

The console shows:

- **Streaming agent output** as it happens
- **Tool calls** as the agent makes them
- **Approval prompts** inline, where the work is happening
- **Token usage** for the running session

Plus **one input line** for talking to the agent.

Sessions are **resumable**, and output is **copyable and exportable**.

A message sent while the agent is working **interrupts** the current turn and resumes the session
with that message, rather than waiting behind it — the input always reaches the agent, and the session
never runs two turns at once. Interrupting a turn that holds a pending approval
[denies that pending action](Safeguards-and-Autonomy#the-gate-fails-closed).

---

## What it is not

It is deliberately **not a PTY**. There is no embedded shell tab.

This is a security decision, not a scope-cutting one:

> Every command therefore flows through the [Safeguards gate](Safeguards-and-Autonomy) and is
> auditable. A real shell tab would let commands bypass it.

A shell tab would be genuinely useful day to day. It would also be an unaudited hole straight
through the tier system — anything typed there executes without a gate, without a log entry, and
without the user's own allowlist applying. The console is worth less and trustworthy; the shell
would be worth more and untrustworthy.

---

## What you use instead

When you want a real shell, or to read code, Talos opens **your own tools** at the right path via
CLI:

| You want | Talos does |
| --- | --- |
| A real shell | Opens your terminal app (iTerm, Ghostty, Terminal) at the project path |
| To read or edit code | Opens the affected files in **your preferred IDE** |

This is consistent with two constraints from [Vision & Principles](Vision-and-Principles):

- **Talos is not a VS Code wrapper** — Talos never embeds a code editor.
- **Talos is not just a terminal** — terminal functions exist to work with the agent, and that is
  all they are for.

You already have a terminal you like and an IDE you like. Talos's job is to hand off to them, not
to replace them badly.
