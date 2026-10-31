---
    type: Design Foundation
    title: "Foundations: Content & Voice"
    description: "The words Talos writes in its own name and never writes, so its voice stays distinct from the agent's."
    tags: [design, content, voice]
    timestamp: 2026-09-11
---
# Foundations: Content & Voice

Content & Voice decides the words Talos writes in its own name, and the words it never writes.

Talos's window holds two speakers: Talos itself — status lines, approval prompts, the guideline
editor — and someone else's agent streaming through the [session console](Session-Console). The
user must never have to guess which one is talking, so voice here is a boundary concern, not a
style concern. A tool whose two speakers sound alike has no boundary, only a diagram of one.

---

## The voice is plain operator

Talos states what happened and what is true now. No apology, no exclamation, no cheer, and no
softening of a destructive action.

| Talos writes | Not |
| --- | --- |
| `Session stopped. 3 files changed, nothing committed.` | `All done! I've stopped the session for you.` |
| `Claude Code exited with status 1. Output above.` | `Oops — something went wrong!` |
| `Denied. Nothing was written.` | `No problem, I won't make that change.` |
| `Delete 4 files? This cannot be undone.` | `Just checking — okay to delete 4 files?` |

A tool that runs autonomous agents on real work earns trust by being precise about consequences,
not by being pleasant about them. Warmth in an approval prompt lowers the felt stakes of the one
screen where the stakes should feel exactly as high as they are.

---

## Talos never says "I"

> **Talos has no first person. Talos's copy is impersonal; agent words carry the agent's name.**

- **Talos's own copy is impersonal**: `Waiting for approval.` `Guideline updated.`
- **The agent's words carry the agent's name**, visually separated from Talos's own copy.
- **Talos never writes "I"** — not `I'm waiting for your approval`, not `I've updated it`.

"**Talos is not an AI**" ([what Talos is not](Vision-and-Principles#talos-is-not-an-ai)), and the
architecture page names the frequent error as collapsing "agent CLI" and "model" into one box,
where "Both diagrams look the same from the user's chair, which is exactly why the error is easy to
make" ([the misreading](Architecture-The-Orchestration-Boundary#the-common-misreading)). A Talos
that says "I" teaches the misreading that page exists to correct. Attribution must therefore
survive VoiceOver, not only visual separation: the speaker is part of what gets announced — see
[Foundations: Accessibility](Foundations-Accessibility#voiceover).

---

## Approval copy

The [tiers](Safeguards-and-Autonomy#tiers) decide when a prompt appears; this page decides what it
says. Every prompt states plainly "**what will happen, where, and whether it can be undone**"
([rules](Safeguards-and-Autonomy#rules)), which fixes four things about the copy:

- **The operation and the target are named**, with counts and paths rather than a category:
  `Delete 4 files in Sources/Talos/Legacy/`, never `Perform a destructive file operation`.
- **Reversibility is stated in the prompt itself**, never in a tooltip or behind a disclosure.
- **The approve control's label names the action** — `Delete 4 files`, never a bare `OK`.
- **No phrasing implies a recommendation.** The prompt reports; the user decides.

A prompt that hides its consequence behind a hover has put the most important word in the sentence
somewhere the keyboard never goes — see
[the prompt's form](Foundations-Interaction-and-Keyboard#the-form-of-an-approval-prompt).

---

## Denial and failure read differently

"**A denial is a normal outcome.** The agent is told it was denied and continues; it never retries
the same denied action silently" ([rules](Safeguards-and-Autonomy#rules)). So denial copy is
neutral and never apologetic — `Denied. Nothing was written.` — never an error color, never an
error icon, never a nudge to approve instead. A denial that reads like a failure teaches users to
stop denying, which disarms the one control that
[cannot be allowlisted away](Safeguards-and-Autonomy#what-is-never-allowlistable).

Failure copy is the other shape. It names **what failed, where, and what state things are in**:
`Push failed: remote rejected non-fast-forward. Local commits intact, nothing pushed.` A message
that drops the state clause sends the user to a terminal to learn what Talos already knew. The
visual treatment of both belongs to
[States & Feedback](Foundations-States-and-Feedback#denial-is-not-failure); words belong here.

---

## Cost copy

The [Monitor Screen](Essential-Tools#monitor-screen) reports cost as "An **estimate**, always
labeled as such in the UI — **never presented as a bill**". Four consequences for the copy:

- **The word "cost" never appears unqualified** — `Estimated cost`, never `Cost`.
- **The label says estimate every time the number is shown**, not once in a footnote or a legend.
- **Token counts are exact and may be stated plainly**, because the agent reports them.
- **A figure Talos could not measure reads `Unavailable`, with the reason** —
  `Unavailable — session log format not recognized`. Never `0`, never `—`, never a blank cell, and
  never the last figure Talos did manage to parse. Each of those reads as a measurement: a zero is a
  cheap session, a dash is a formatting choice, and a blank is a bug the user will look for elsewhere.
  When the count is unavailable the cost derived from it is too, and it says so on its own line rather
  than inheriting the label from a neighbour. What produces this state is
  [a log format that changed](Essential-Tools#when-the-log-format-changes).

A number the user reads as a bill is one they reconcile against a real invoice, and the first
mismatch costs the screen its credibility.

---

## The lexicon

One concept has one name. A synonym in the UI is a second concept the user has to rule out.

| Term | Means | Never write |
| --- | --- | --- |
| **Session** | One run of one agent through the Talos pipeline | `chat`, `conversation`, `thread` |
| **Agent**, and the agent's own name | The connected agent CLI Talos spawns, named wherever its output appears | `the AI`, `Talos's AI`, `the bot` |
| **Session console** | The surface that is "an **agent session console, not a shell**" | `terminal`, `shell`, `PTY` |
| **Approve** / **Deny** | The two outcomes of a Safeguards gate | `allow`/`block`, `accept`/`reject` |
| **Guideline** | An editable guideline file | `rule`, `instruction`, `prompt` |
| **Spec Drive** | The directory holding the project's source of truth | `docs`, `the wiki`, `specs folder` |
| **Project Library** | The five-part per-project configuration | `project settings`, `config` |
| **Safeguards** | The tier system and the gate that enforces it | `permissions`, `security settings` |
| **Monitor Screen** | The tokens, estimated cost, and success-rate surface | `dashboard`, `analytics`, `stats` |
| **Assistant**, **Automator**, **Advisor**, **Self-improver** | The four sub-functions, spelled as in [how Talos works](Home#how-talos-works) | `persona`, `mode`, `plugin` |
| **Estimate** | What Talos can know about cost | `actual`, `total`, `spend` |
| `Coming soon` | The status of [Advisor](Sub-function-Advisor) and [Self-improver](Sub-function-Self-improver) | `Beta`, `Soon`, `Planned` |

[MVP DoD](MVP-Definition-of-Done) item 6 requires the two scheduled sub-functions to be **visible
and marked "Coming soon"**, so that is the exact string and the only string. Such a surface shows
what it will do and never presents a control that does nothing, because a dead control is
[deceptive design](Vision-and-Principles#talos-is-not-a-place-for-deceptive-design).

---

## Localization

Talos v1.0 ships **English only**, with **every user-facing string externalized from day one** in a
String Catalog. A hardcoded user-facing string is a defect. Layouts tolerate string growth, assumed
at up to **+40%**, the tolerance [text size](Foundations-Accessibility#text-size) already asks for.
**RTL is deferred, not precluded**: no layout may assume left-to-right in a way a later mirror
would have to undo. Retrofitting externalization touches every view; adding a language is a content
job. That asymmetry is the whole decision.

The translation system is not negotiable at runtime, either:
[Root Talos Guidelines](Talos-Guidelines#root-talos-guidelines) list "translation system" among
their examples, so it is developer-owned and compiled in. No session, user, or agent edits it.

---

## Writing mechanics

- **Sentence case for everything**, visible button text included: `Stop session`, not `Stop Session`. A control may instead be an icon, whose accessible (VoiceOver) label still follows sentence case.
- **No terminal punctuation on labels, buttons, or column headers.** Full stops inside sentences.
- **Numbers as digits** — `3 files`, `1 session`, never `three files`.
- **Paths, commands, and branch names in monospace**, so a literal never reads as prose.
- **Never a word the user did not choose over a word they did.** If the user named the project
  `talos-ios`, that is its name in every string Talos writes about it.
