---
    type: Release Gate
    title: MVP Definition of Done
    description: The checklist that must all be true for Talos v1.0 to ship.
    tags: [mvp, release, dod]
    timestamp: 2026-08-07
---
# MVP Definition of Done

Talos **v1.0 ships** when all of the following are true.

---

## Checklist

| # | Criterion |
| --- | --- |
| 1 | A user installs via **DMG or Homebrew**, launches, and completes the [Starting Guide](Essential-Tools#starting-guide). |
| 2 | A project is added, and Talos generates a valid **`.talos/`** with all five [Project Library](Project-Library) parts. |
| 3 | **Claude Code** is connected as an [agent adapter](Architecture-The-Orchestration-Boundary#agent-adapters) and drives a real session end to end. |
| 4 | [Assistant](Sub-function-Assistant) answers a real question about the project using [Spec Drive](Project-Library#spec-drive) context. |
| 5 | [Automator](Sub-function-Automator) performs a real mutation — **moves a board item and opens a PR** — with the [Safeguards gate](Safeguards-and-Autonomy) firing on each and **a denial handled cleanly**. |
| 6 | [Advisor](Sub-function-Advisor) and [Self-improver](Sub-function-Self-improver) are **visible and marked "Coming soon"**, with their data models in place. |
| 7 | The [Monitor Screen](Essential-Tools#monitor-screen) shows **tokens, estimated cost, duration, and success rate** for every session run. |
| 8 | [Chat history](Essential-Tools#chat-history-management) and [local memories](Essential-Tools#local-persistent-memories) are browsable, exportable, and deletable. |
| 9 | Every **[performance budget](Vision-and-Principles#budgets-that-make-the-above-testable)** is met. |
| 10 | Every **[accessibility gate](Essential-Tools#accessibility)** is met. |
| 11 | **No model API client, no MCP client, and no model API key** exists anywhere in the Talos codebase. |

---

## Notes on the harder criteria

**#2 — "all five parts"** counts a [Spec Drive declared absent](Project-Library#when-a-project-has-no-spec-drive)
as present. The part exists and holds an explicit value; a project whose spec location is genuinely
unknown to Talos is the failure this criterion catches, and a project that honestly records having
none is not.

**#5 — "a denial handled cleanly"** is the real test, not the happy path. Anyone can build an
automator that works when you say yes. The requirement is that saying *no* leaves the agent
informed, the session alive, and nothing half-applied.

**#9 and #10 are gates, not aspirations.** They block the release. The budgets exist precisely so
that "lightweight" and "accessible" are not opinions at review time.

**#11 is checkable by grep.** It is the enforcement mechanism for
[the orchestration boundary](Architecture-The-Orchestration-Boundary) — the rule that everything
else in Talos depends on. If this criterion fails, the architecture has drifted and the fix is not
cosmetic.

---

## Deliberately out of scope for v1.0

Not because they are unimportant, but because shipping them now would compromise the above:

- Advisor and Self-improver **running** (their structure ships; their schedulers do not)
- Agent adapters beyond Claude Code
- Any [post-MVP project](Roadmap-Post-MVP)
- A PTY shell in the [session console](Session-Console)
