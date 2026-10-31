---
    type: Design Foundation
    title: "Foundations: Interaction & Keyboard"
    description: "How every action is reached, which key performs it, and which key is deliberately left unbound."
    tags: [design, keyboard, accessibility]
    timestamp: 2026-08-11
---
# Foundations: Interaction & Keyboard

Interaction and keyboard decide how every action in Talos is reached, which key performs it, and
which key is deliberately left unbound.

Talos already has a keyboard ban and a keyboard gate. The
[safeguards rules](Safeguards-and-Autonomy#rules) forbid "no approve-by-Enter on irreversible
actions", and the [accessibility gate](Essential-Tools#accessibility) requires "Complete
**keyboard navigation** with no mouse-only paths". Between them, not one keybinding is named.

A prohibition on one key is not a keyboard specification. A rule that says only what may not happen
gets satisfied differently on every surface: one view binds `↩` to approve at write tier, the next
binds nothing, and neither contradicts the ban. This page is the positive specification the ban
sits inside — one of the five [foundations](Design-System#the-five-foundations).

---

## The shortcut map

This table is authoritative. A surface that binds one of these keys elsewhere is a bug.

| Action | Key | Notes |
| --- | --- | --- |
| Send message | `⌘↩` | the input line is multi-line; bare `↩` inserts a newline |
| Stop the running session | `⌘.` | always available while a session runs; stop kills the process |
| Approve a **write**-tier action | `⌘↩` | explicit modifier, never bare `↩` |
| Approve an **irreversible / outward-facing** action | none | no keyboard shortcut exists; `↩` is unbound |
| Deny | `⎋` | denial is a normal outcome, so the cheapest key is the safe one |
| Move focus to the next / previous surface | `⌘⌥→` / `⌘⌥←` | cycles the top-level surfaces in the sidebar, in sidebar order, and wraps; see [App Shell & Navigation](App-Shell-and-Navigation#moving-between-surfaces) |
| Focus the input line | `⌘L` | |
| Open the project in the preferred IDE | `⌘⇧O` | see the hand-off table on [Session Console](Session-Console#what-you-use-instead) |
| Open a terminal at the project path | `⌘⇧T` | |

`⌘↩` sends and approves at write tier because both are the ordinary forward move and both are
recoverable — a write-tier edit is in git. `⎋` denies because "**A denial is a normal outcome**"
([safeguards rules](Safeguards-and-Autonomy#rules)). The costly outcome gets no shortcut at all.

---

## Return never approves an irreversible action

> **`↩` never approves an irreversible or outward-facing action on any surface.**

An irreversible approval is reachable only by pointer, or by tabbing to the button and activating
it deliberately. There is no shortcut to be added later.

`↩` is the key a user presses to get past something: it clears prompts nobody read and confirms
defaults nobody chose, faster than reading is possible. The
[irreversible / outward-facing tier](Safeguards-and-Autonomy#tiers) "**Always** requires
in-the-moment approval" and is "**Not allowlistable. Ever.**" — the one tier where getting past
something must cost more than a reflex. The rule "is not politeness". It is the
[no deceptive design](Vision-and-Principles#talos-is-not-a-place-for-deceptive-design) constraint
"applied to the one screen where a misclick costs the most"
([safeguards rules](Safeguards-and-Autonomy#rules)), and a reflex is the cheapest way to induce it.

---

## No mouse-only paths

Every action Talos offers is reachable by keyboard. Not most of them — the gate reads "no
mouse-only paths", so one pointer-only affordance fails
[MVP DoD item 10](MVP-Definition-of-Done#checklist).

Where a surface has a pointer gesture, the gesture is a shortcut for an action that is already
keyboard-reachable. A gesture that is an action's sole path is out of reach of VoiceOver too — two
gates failed instead of one ([Foundations: Accessibility](Foundations-Accessibility)).

---

## Focus

- **Focus order follows reading order.** Tab moves through a surface the way the surface reads.
- **Focus is always visible.** A focused control that does not look focused is a keyboard user's
  dead end — the app has an active target and the user has to guess which one.
- **Focus never moves on its own**, with the single exception below.

### The one sanctioned interruption

Focus moves unasked in exactly one case: when a new approval prompt appears. That is the one
interruption the SPEC sanctions, because the gate "**interrupts** the reply" and sits "between the
agent's intent and actual execution"
([the common misreading](Architecture-The-Orchestration-Boundary#the-common-misreading)). A prompt
the user has to go find holds the session open while nobody knows it is waiting. When it resolves,
focus returns where it was.

### Streaming output never steals focus

The agent produces text continuously and the console keeps scrolling. The user's cursor stays where
the user put it. Output that pulled focus would take the input line away several times a second for
the length of a reply — the whole time the user has anything to say.

---

## The stop guarantee is an interaction rule

The user can "**stop any running session immediately**, and stop means the process is killed"
([safeguards rules](Safeguards-and-Autonomy#rules)). That is a safeguard and equally a statement
about the interface: a guarantee the user cannot reach in time is not one. Stop is therefore always
reachable at `⌘.`, always visible while a session runs, and never behind a menu, a disclosure, or a
confirmation.

A stop button that needs confirming is not a stop button. The confirmation arrives while the user
is watching an agent do the wrong thing, and it spends the seconds the guarantee exists to save.

Talos is [one window](App-Shell-and-Navigation#one-window), so `⌘.` is a single app-scoped command
and the guarantee does not depend on which window has focus — see
[stop stays reachable](App-Shell-and-Navigation#stop-stays-reachable).

---

## First feedback under 100 ms

The budget "Any UI interaction to first feedback | < 100 ms"
([budgets](Vision-and-Principles#budgets-that-make-the-above-testable)) is an interaction rule and
not only a performance one: every keypress produces a visible acknowledgement before the work
behind it finishes. So a long operation shows its state rather than freezing — an interface that
stops answering has already told the user it crashed. What that state looks like belongs to
[States & Feedback](Foundations-States-and-Feedback).

---

## The form of an approval prompt

The prompt states plainly "**what will happen, where, and whether it can be undone**"
([safeguards rules](Safeguards-and-Autonomy#rules)) before any control in it is reachable — the
sentence first, the controls after, in reading order and focus order alike.

- **No pre-checked destructive default.** Nothing in a prompt is armed on arrival.
- **Deny and approve are never adjacent and identical.** Two controls that look the same, side by
  side, make the outcome a question of aim.
- **The irreversible tier's approve control is never the default control.** Default means the one
  `↩` activates, and [`↩` is unbound here](#return-never-approves-an-irreversible-action).
- **Which actions fall in which tier** is [the tier table](Safeguards-and-Autonomy#tiers), not this
  page.

---

## Menus carry the shortcuts

Every shortcut in [the shortcut map](#the-shortcut-map) appears in the menu bar beside its command.

A shortcut a user cannot discover is a shortcut for whoever wrote it. The menu bar is where macOS
lets a user search for a command and where VoiceOver enumerates what an app can do, so a keystroke
with no menu entry is one the [accessibility gate](Essential-Tools#accessibility) cannot see.
