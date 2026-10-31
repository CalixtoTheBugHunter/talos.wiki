---
    type: Process
    title: Verification
    description: How a release is verified on a developer machine for the gates CI cannot assert.
    tags: [process, release, verification]
    timestamp: 2026-08-12
---
# Verification

How a release is verified on a developer machine, for the gates
[CI](Engineering-Standards#ci-pipeline-order) cannot assert.

This page is **narrow on purpose.** Everything a hosted runner can check is already a required status
check, and [CI pipeline order](Engineering-Standards#ci-pipeline-order) owns that list. This page owns
only what is left over — and it exists because
[MVP Definition of Done](MVP-Definition-of-Done#notes-on-the-harder-criteria) says of the two release
gates:

> **#9 and #10 are gates, not aspirations.** They block the release.

A gate no runner can assert is still a gate. Left undocumented it becomes the one nobody checks, which
is [why a budget with no measurement is an unmet budget](Vision-and-Principles#budgets-that-make-the-above-testable):
"A principle you cannot measure is a wish."

---

## What CI cannot assert, and why

| Gate | Why a hosted runner cannot assert it |
| --- | --- |
| **Frame rate during Liquid Glass animation** | GitHub-hosted macOS runners are not ProMotion displays. The budget is "120 fps on ProMotion, no dropped frames"; a 60 Hz runner cannot distinguish a met budget from a breached one |
| **VoiceOver behavior** | `a11y` asserts labels, hints, and roles. Whether the *spoken result* is comprehensible is a judgement, and the gate requires "Full **VoiceOver** labeling" |
| **Reduce Transparency usability** | `a11y` runs every surface with the setting on. That Liquid Glass "must still be fully usable with that identity switched off" ([Accessibility](Essential-Tools#accessibility)) is not a pass/fail a check reads |
| **[DoD #5](MVP-Definition-of-Done#checklist) — a denial handled cleanly** | The criterion is that saying no "leaves the agent informed, the session alive, and nothing half-applied" — three conditions about a live agent session, which the [test suite installs nothing](Engineering-Standards#the-suite-installs-nothing) rule keeps out of CI by design |

Everything else is CI's. **Nothing on this page duplicates a required check** — a gate verified in two
places is a gate whose two results eventually disagree.

---

## The measured half: `Scripts/verify-local.sh`

The budgets that reduce to a number are recorded by **Instruments driven from the command line**, via
`xctrace`, wrapped in one committed script so every release measures the same way.

| Budget | Instruments template |
| --- | --- |
| Idle memory, active memory | `Allocations`, `Leaks` |
| Cold launch to interactive | `App Launch` |
| Idle CPU, no polling timers | `Time Profiler`, `TimerArms` |
| Frame rate during Liquid Glass animation | `Animation Hitches` |

App bundle size is not on this list: `perf-budget` is a hosted-runner check with nothing stopping it
from asserting a static build property, so it does, and this script does not duplicate it — per this
page's own rule above, "nothing on this page duplicates a required check."

The script prints **measured value beside SPEC budget** and exits non-zero on breach. The GUI is for
*diagnosing* a breach; the script is for *asserting* it. A timeline somebody read produces an opinion,
and [a release gate is not an opinion at review time](MVP-Definition-of-Done#notes-on-the-harder-criteria).

`Allocations` rather than an XCTest memory metric for one specific reason: the active-memory budget is
"< 400 MB **excluding the agent process**", and only a tool that attributes allocations per process can
honor that exclusion.

### Where it runs

**On an internal ProMotion display, not mirrored, with no external display driving the window.** The
frame-rate row is the only one that depends on the hardware, and running it on a 60 Hz external panel
reports a breach that is not one — a false failure teaches the reader to skip the check, which costs
more than the check was worth.

---

## The manual half

Four checks that are judgement rather than measurement. Each is run before a
[release tag](Engineering-Standards#releases) is pushed:

1. **A VoiceOver pass** over every surface the release touched, driven keyboard-only.
2. **A Reduce Transparency pass** over the same surfaces, confirming no meaning was carried by the
   material — the requirement the [Accessibility gate](Essential-Tools#accessibility) singles out.
3. **A Reduce Motion pass**, confirming no state is communicated only by an animation.
4. **The denial path** of [DoD #5](MVP-Definition-of-Done#notes-on-the-harder-criteria): deny a gated
   action and confirm the agent is informed, the session is alive, and nothing is half-applied.

The list is four items and stays short deliberately. A twelve-item manual checklist is skimmed by the
third release, and a skimmed check is
[indistinguishable from a passing one](Engineering-Standards#the-suite-installs-nothing).

For *what* each accessibility row requires, the authority is
[Foundations: Accessibility § How the gate is checked](Foundations-Accessibility#how-the-gate-is-checked)
and [Essential Tools § Accessibility](Essential-Tools#accessibility). This page says only **when** the
manual ones are run and **where**.

---

## The result is recorded, not asserted

**Measured values are written onto the release's board item, with the date and the machine.** Not
"budgets pass" — the numbers.

This is the same standard [closing an item](Engineering-Standards#closing-an-item-is-the-authoring-gate-run-backwards)
already holds: "A criterion that cannot be evidenced is not met." A recorded series is also the only way
a *gradual* regression is visible, which is what [#26](https://github.com/CalixtoTheBugHunter/talos/issues/26)
requires of the automated gates and what makes the manual ones worth running more than once.

A release whose manual checks were not run is a release whose gates 9 and 10 are unverified, and
[an unmet gate is not a known issue shipping alongside the release; it is the release not shipping](MVP-Definition-of-Done#notes-on-the-harder-criteria).
