---
    type: Feature Spec
    title: "App Shell & Navigation"
    description: "How many windows Talos has, which surface lives where, and what a notification brings the user back to."
    tags: [design, navigation, windows]
    timestamp: 2026-08-11
---
# App Shell & Navigation

How many windows Talos has, which surface lives where, and what a notification brings the user back
to.

The [foundations](Design-System#the-five-foundations) settle how a surface behaves — its
[five states](Foundations-States-and-Feedback#the-five-states-every-surface-owes), its
[shortcuts](Foundations-Interaction-and-Keyboard#the-shortcut-map), its
[layout at 200%](Foundations-Accessibility#text-size). They settle nothing about how many windows
those surfaces are spread across, and that answer changes what `⌘⌥→` moves between and what a
notification reopens. This page is that answer, decided in
[decision 57](Decision-Log#design-decisions).

This page is **not** a sixth foundation. There are
[five](Design-System#the-five-foundations), and this page is bound by all of them.

---

## One window

> **Talos is one window.**

One window holds a sidebar and a content area. Every project the user has added is in that sidebar,
and switching project changes what the content area shows rather than which window is in front.

The scene structure, named concretely:

| Scene | Holds |
| --- | --- |
| `Window("Talos", id: "main")` | The sidebar and the content area — the app |
| `Settings` | Preferences, reached at `⌘,` — the standard macOS settings scene |
| `Window` (one auxiliary) | The [Starting Guide](Essential-Tools#starting-guide) |

No `WindowGroup`, so the main window is unique and there is never a second copy of it. No
`DocumentGroup`. No `UtilityWindow`.

### What was rejected, and by which line

**A window per project** — `WindowGroup(for:)`, one window per project — reads
"[a developer runs several](Foundations-States-and-Feedback#notifications)" most literally and gives
each project full width. It was rejected on three counts. It multiplies Talos's own UI cost against
"Idle memory (app open, no session) | < 150 MB"
([budgets](Vision-and-Principles#budgets-that-make-the-above-testable)) with no decided answer for
how that headroom is split. It multiplies [decision 26](Decision-Log#foundational-decisions)'s
denial case — a prompt that cannot be presented because "the window is gone" is a **denial**, so
every additional closable window is another way for work the user never refused to be refused. And
it makes `⌘.` a guarantee that has to hold per window, when
[the stop guarantee](Foundations-Interaction-and-Keyboard#the-stop-guarantee-is-an-interaction-rule)
is written as one that always holds.

**A document-style model** — `DocumentGroup`, a project or session opened and saved as a document —
was rejected by [Project Library § Where it lives](Project-Library#where-it-lives). A document model
makes Talos the owner of the thing the user opens and saves, and that section says the repository
owns it: `.talos/` is "**versioned in the project repository**", "Everything under `.talos/` is
**plain text**", and "A human can read and edit it without Talos, and any agent can read it." A
document Talos owns the lifecycle of is a second answer to who owns that directory.

**One window is also the [KISS](Vision-and-Principles#talos-is-not-complicated) answer.** "KISS at
all times" is a constraint on the number of things a user has to hold in their head, and a window
count is the first of them.

---

## Every surface, placed

Every top-level MVP surface, and where it is:

| Surface | Where |
| --- | --- |
| **Projects** | The sidebar's top level. Selecting one sets what every surface below is about |
| **Sessions** | Under the selected project in the sidebar; the selected session opens in the content area as the [Session Console](Session-Console) |
| **[Monitor](Essential-Tools#monitor-screen)** | A sidebar surface, in the content area when selected |
| **[Chat History](Essential-Tools#chat-history-management)** | A sidebar surface |
| **[Local memories](Essential-Tools#local-persistent-memories)** | A sidebar surface |
| **[Project Library](Project-Library)** | A sidebar surface |
| **[Starting Guide](Essential-Tools#starting-guide)** | Its own window, not a sidebar surface |
| **Settings** | The `Settings` scene at `⌘,`, not a sidebar surface |

The Starting Guide is its own window because it is "**Skippable at any time**, and **re-openable
later** — never a blocking wall" ([Starting Guide](Essential-Tools#starting-guide)). A surface that
is skippable cannot be the content area's first state, and a surface that is re-openable later needs
somewhere to be opened *to* that does not displace the work in progress.

### The four sub-functions are not top-level surfaces

All four activate by "**User selection**" or an "**Automatic schedule**"
([how Talos works](Home#how-talos-works)) — never by navigating to a screen. So a sub-function is
**selected within a session**, in the content area, and is not a sidebar destination:

| Sub-function | In the MVP shell |
| --- | --- |
| [Assistant](Sub-function-Assistant) | Selectable in a session |
| [Automator](Sub-function-Automator) | Selectable in a session |
| [Advisor](Sub-function-Advisor) | Present in the same selector, **disabled and marked "Coming soon"** |
| [Self-improver](Sub-function-Self-improver) | Present in the same selector, **disabled and marked "Coming soon"** |

Advisor and Self-improver are present rather than hidden because
[DoD](MVP-Definition-of-Done#checklist) item 6 requires them "**visible and marked 'Coming
soon'**". Their status is never carried by color alone — see
[Foundations: Accessibility](Foundations-Accessibility#never-by-color-alone).

---

## Moving between surfaces

`⌘⌥→` and `⌘⌥←` move to the **next and previous top-level surface in the sidebar**, in sidebar
order, wrapping at each end. [The shortcut map](Foundations-Interaction-and-Keyboard#the-shortcut-map)
is authoritative on the keys themselves and says so: "A surface that binds one of these keys
elsewhere is a bug."

Sidebar order is the cycle order, because
"[**Focus order follows reading order**](Foundations-Interaction-and-Keyboard#focus)". Two limits
follow:

- **It never changes the selected project.** Moving between surfaces is not moving between projects.
- **It moves focus only because a key was pressed.** "**Focus never moves on its own**", and the one
  sanctioned interruption is a new approval prompt
  ([§ Focus](Foundations-Interaction-and-Keyboard#focus)).

Every one of these keys "appears in the menu bar beside its command"
([menus carry the shortcuts](Foundations-Interaction-and-Keyboard#menus-carry-the-shortcuts)), so
each surface is reachable from the View menu as well as by keystroke.

---

## What a notification reopens

Talos notifies when "a **session needs the user**" or when "a **session ended**" while Talos was not
in front, and "Every notification **names the project and the session**"
([§ Notifications](Foundations-States-and-Feedback#notifications)). Activating one therefore has a
single, named destination:

1. **The main window comes forward.** If it was closed, it is reopened first —
   `openWindow(id: "main")`.
2. **The project the notification named is selected**, then the session it named.
3. **The pending approval prompt is revealed** where the work is happening — inline in the
   [Session Console](Session-Console#what-it-is), as the console already shows "**Approval prompts**
   inline".

What activating a notification never does is decide anything: "**An approval is never granted from a
notification.**" It "takes the user there rather than acting for them" (same section).

### Closing the main window is not quitting, and not a stop

The window can be closed while a session runs. Doing so ends neither the session nor the app, and
[decision 26](Decision-Log#foundational-decisions) is why: a prompt that cannot be presented because
"the window is gone" is a **denial**, logged with Talos as the actor. A window that could not be
brought back would convert every pending approval into work the user never refused. So the window is
reopenable for as long as the app runs, and a pending prompt "**waits indefinitely, with no
timeout**" until it is.

Quitting Talos is a different act, and it does deny what is pending — see
[what is restored across launch](#what-is-restored-across-launch).

---

## Stop stays reachable

`⌘.` is one **app-scoped** command, in the menu bar, with no per-window copy and no cross-window
focus order to reason about. That is what makes
"[always reachable at `⌘.`, always visible while a session runs, and never behind a menu, a
disclosure, or a confirmation](Foundations-Interaction-and-Keyboard#the-stop-guarantee-is-an-interaction-rule)"
hold by construction rather than by every window remembering to honor it.

- **`⌘.` stops the session the sidebar has selected.** One selection, so one target.
- **A running session's indicator stays visible whichever surface is shown** — the guarantee includes
  "always visible while a session runs", and a session running behind a surface the user navigated
  away from is the case that tests it.
- **Stop kills the whole process tree**, per
  [decision 31](Decision-Log#foundational-decisions). Nothing about the window model changes that.

---

## What is restored across launch

| Restored | Not restored |
| --- | --- |
| The main window's frame | Any running session |
| The sidebar selection — project and surface | Any pending approval prompt |
| The text-size setting, already persisted by [decision 21](Decision-Log#design-decisions) | The Starting Guide window |

**A running session is not restored** because its process died with the app. Sessions are
"**resumable**" ([Session Console](Session-Console)), and resuming one is the user's act rather than
something launch does on their behalf.

**A pending approval prompt is not restored** because it no longer exists. Quitting is one of the
cases [decision 26](Decision-Log#foundational-decisions) names — "a prompt that cannot be presented
(UI failure, window gone, app quitting) is a denial, logged with Talos as the actor" — so the prompt
was decided at quit. Re-presenting it at launch would ask the user to approve an action that is
already recorded as denied, and would ask about a session that is no longer running.

**The Starting Guide does not reopen on its own**, having been skippable in the first place.

Restoration is Talos's own state, saved on change and never on a schedule — "Idle CPU | ~0%, no
polling timers" ([budgets](Vision-and-Principles#budgets-that-make-the-above-testable)) applies to
writing restoration state as much as to reading anything else, per
[nothing polls](Foundations-States-and-Feedback#nothing-polls).

---

## Checked against the budgets

One window means **one view hierarchy regardless of how many projects are open**. With three
projects open, Talos holds one sidebar, one content area, and three project *models* — the window
count does not follow the project count, so idle memory does not scale with it and cold launch
builds one window.

That is the property this page records. It is **not** a measurement:

- The [budgets](Vision-and-Principles#budgets-that-make-the-above-testable) are asserted by
  `Scripts/verify-local.sh` driving Instruments via `xctrace`, per
  [decision 49](Decision-Log#engineering-decisions) and [Verification](Verification).
- They are measured against the shell that implements this page, not against this page.
- **How budget headroom is allocated between changes is still unspecified**, and this page does not
  answer it. It only removes the multiplier a per-project window model would have added.

---

## Checked against 200% text size

The sidebar-plus-content structure is `NavigationSplitView`, so the collapse behavior at large text
sizes is **the platform's**: Talos "defines no design language of its own. It adopts the platform's,
completely" ([the platform is the design system](Design-System#the-platform-is-the-design-system))
and gets Liquid Glass "by inheriting it, never by applying it"
([decision 20](Decision-Log#design-decisions)).

Two constraints on the shell follow from
"[**Every surface holds its layout at 200%**](Foundations-Accessibility#text-size): no clipping, no
truncation that removes meaning, no overlap":

- **No third permanent column.** Where a surface needs an inspector, it is a toggle rather than
  permanent chrome. Three fixed columns is where a 200% layout runs out of width.
- **No fixed sidebar width**, and "**No fixed point sizes anywhere**"
  ([§ Text size](Foundations-Accessibility#text-size)).

Localization compounds it: layouts also tolerate **+40% string growth**
([localization](Foundations-Content-and-Voice#localization)).

This is demonstrated on the shell, by
[#107](https://github.com/CalixtoTheBugHunter/talos/issues/107)'s criterion that layout holds at the
largest supported text size — not asserted here.

---

## What this page does not decide

- **The visual design of any surface.** That is the [foundations](Design-System) and the surface's
  own page.
- **The sidebar's own sections and ordering beyond the cycle order** above.
- **How budget headroom is split between changes** — still unspecified, and a gap for the first
  change that needs it to raise rather than answer.
