# Decision Log

Every binding decision in Talos, with the reasoning kept short. **A decision here is binding until
changed here.** When this log and the code disagree, the log wins and the code is a bug.

New decisions are appended, never rewritten. If a decision is reversed, the old row stays and a new
row supersedes it, so the history of *why* remains readable.

---

## Foundational decisions

| # | Question | Decision | Date |
| --- | --- | --- | --- |
| 1 | Model APIs or agent CLIs? | Neither directly — Talos is a pure orchestration bridge; connected agents perform all MCP/CLI actions. See [the orchestration boundary](Architecture-The-Orchestration-Boundary) | 2026-08-07 |
| 2 | Stack and distribution? | SwiftUI, macOS 26+, unsandboxed, notarized DMG + Homebrew cask. See [Technology & Distribution](Technology-and-Distribution) | 2026-08-07 |
| 3 | MVP scope? | Assistant + Automator ship; Advisor + Self-improver visible as "Coming soon" with structure ready to scale | 2026-08-07 |
| 4 | Autonomy model? | Tiered, deny-by-default; irreversible actions never allowlistable. See [Safeguards & Autonomy](Safeguards-and-Autonomy) | 2026-08-07 |
| 5 | Where does config live? | Versioned in the repo under `.talos/`; secrets in Keychain only. See [Project Library](Project-Library#where-it-lives) | 2026-08-07 |
| 6 | What is the terminal? | Agent session console, not a PTY shell. See [Session Console](Session-Console) | 2026-08-07 |
| 7 | How is cost measured? | Parse agent session logs, map to shipped price tables, label cost as an estimate. See [Monitor Screen](Essential-Tools#monitor-screen) | 2026-08-07 |
| 8 | License? | Apache-2.0 — patent grant, and no copyleft barrier to adoption inside companies | 2026-08-07 |
| 25 | Which tier does an **unrecognized** action land in? | **The most restrictive one — irreversible / outward-facing**, never read. So it always prompts in the moment and can never be allowlisted, and a new action type is classified explicitly in code with a test. Refines [decision 4](#foundational-decisions). Defaulting to read fails *silently* — a misclassified action does not error, does not log a denial, and does not prompt, so the first evidence is the thing it did. This is also what makes the open [action-type taxonomy](#open-questions) safe to leave open: anything outside it is gated at the top tier rather than waved through. See [action classification](Safeguards-and-Autonomy#action-classification) | 2026-08-07 |
| 26 | What happens when the gate cannot obtain a decision? | **It denies — it never proceeds and never assumes consent.** A prompt that cannot be presented (UI failure, window gone, app quitting) is a denial, logged with Talos as the actor. A prompt the user has simply not answered **waits indefinitely, with no timeout**: an approval on a clock is consent nobody gave, and a denial on a clock is an outcome the user did not choose recorded against them. The session stays alive, Talos notifies that it needs the user, and `⌘.` stays reachable. See [the gate fails closed](Safeguards-and-Autonomy#the-gate-fails-closed) | 2026-08-07 |
| 31 | Does "stop means the process is killed" include the agent's children? | **Yes — stop kills the whole process tree, and a surviving child is a failed stop rather than a partial one.** An agent CLI runs build tools, test runners, and package managers, so the process Talos holds a handle to is rarely the one doing the work. An orphan keeps writing files and spending money after the user was told the session ended, and it does so outside the gate, because the session that would have intercepted its next action is gone. Refines [decision 4](#foundational-decisions). The assertion is that nothing survives, not that a signal was sent. See [stop kills the tree](Safeguards-and-Autonomy#stop-kills-the-tree) | 2026-08-07 |
| 32 | Is an agent CLI's own permission prompt an approval? | **No. The gate is Talos's, and an adapter never answers on the user's behalf.** An adapter surfaces the CLI's request and carries back the decision the gate produced; it also never launches its CLI in a mode that suppresses or pre-approves those prompts. This is why a tool call and a permission request are **distinct, separately typed events**: they arrive on the same stream in a similar shape, so one event type makes the [interception that separates an orchestrator from a passthrough](Architecture-The-Orchestration-Boundary#the-common-misreading) depend on which string an adapter matched. An adapter that confirms a prompt itself grants consent no user gave, and the [audit log](Safeguards-and-Autonomy#rules) then names an actor who never decided. See [a tool call and a permission request are two events](Architecture-The-Orchestration-Boundary#a-tool-call-and-a-permission-request-are-two-events) | 2026-08-07 |
| 35 | What happens when a project has no Spec Drive? | **Talos adds the project, records the absence as a declared state in `spec.yaml`, and offers to create one.** The offer writes to a third-party system, so it is [irreversible / outward-facing](Safeguards-and-Autonomy#tiers) — in-the-moment approval, never allowlistable — and declining is a normal outcome that leaves the project fully usable. Both sub-functions still run, and **every answer or proposed change produced without spec context is marked at the point of use**, not only as a project-level banner. A project in this state still meets [DoD](MVP-Definition-of-Done#checklist) item 2. The three alternatives each break a stated constraint: refusing puts a [blocking wall](Essential-Tools#starting-guide) on a user's first action, silent scaffolding spends the user's namespace on a decision they were never shown, and warning-only degradation never marks the output that is actually degraded — which is [deceptive design](Vision-and-Principles#talos-is-not-a-place-for-deceptive-design), since the user cannot weigh an answer whose missing input is invisible. Declaring absence rather than leaving the key empty is what stops each consumer inferring a different answer from silence. See [when a project has no Spec Drive](Project-Library#when-a-project-has-no-spec-drive) | 2026-08-07 |
| 36 | Which Spec Drive providers does v1.0 support? | **GitHub Wikis only, behind a provider interface** that Confluence and other tools plug into without touching Talos core — the same shape as [`board.yaml`](Project-Library#board)'s column mapping. A Spec Drive is always a third-party system the team already writes specs in; Talos does not offer a local directory as a Spec Drive kind, because a spec location only Talos knows about is a second source of truth that nobody outside Talos maintains, and it would be the copy that goes stale. Supersedes the local-directory location kind assumed by the Spec Drive parsing and indexing issues. See [Spec Drive](Project-Library#spec-drive) | 2026-08-07 |

Decisions 25, 26, 31, and 32 are [Project Safeguards](Project-Library#safeguards) — rank 2 of the
[authority order](Talos-Guidelines#authority-order), where the AI-editable column reads `❌ Never`.
[Self-improver](Sub-function-Self-improver) may never modify Safeguards or its own tier.

---

## Engineering decisions

| # | Question | Decision | Date |
| --- | --- | --- | --- |
| 9 | Test and lint toolchain? | **Swift Testing** + **SwiftLint** + **SwiftFormat**, with XCUITest for E2E. Chosen over XCTest-only because a `@Test` reads as a statement of the spec it verifies; chosen over Apple's `swift-format` alone because SwiftLint's correctness rules earn their configuration cost. See [Engineering Standards](Engineering-Standards#toolchain) | 2026-08-07 |
| 10 | Commit and release convention? | **Conventional Commits**, squash-merge only, linear history, signed commits and tags, **tag-driven** release to notarized DMG + Homebrew cask. The commit format is the input to the generated changelog, not a style preference. See [Engineering Standards](Engineering-Standards#git-conventions) | 2026-08-07 |
| 11 | How is the orchestration boundary enforced? | A **spec-guard** CI check greps for model API hostnames, model SDK imports, MCP client dependencies, and API-key-shaped strings. Automates [MVP DoD](MVP-Definition-of-Done) item 11 as a required check, because that item is what the architecture rests on and is the easiest to violate accidentally | 2026-08-07 |
| 18 | Which part of Talos may spawn a subprocess? | **Only the [agent adapter layer](Architecture-The-Orchestration-Boundary#only-the-adapter-layer-spawns-a-process)** — concretely the `TalosAdapters` module. Confining spawning to one module makes [MVP DoD](MVP-Definition-of-Done) item 11 checkable by the compiler and not only by grep, and keeps the [stop guarantee](Safeguards-and-Autonomy#rules) enforceable in one place. Stated here as a layer rather than a module name so a Swift-level rename cannot make the SPEC wrong; the module name is fixed by the module-boundary board item | 2026-08-07 |
| 33 | Which side parses the agent's token usage? | **The adapter, which reports [structured data](Architecture-The-Orchestration-Boundary#the-adapter-reports-tokens-as-structured-data) — counts and a model name — across the boundary.** The [Monitor Screen](Essential-Tools#monitor-screen) never learns a log format. Each CLI reports usage in its own shape, so whichever side parses it holds per-agent knowledge, and a Monitor that parsed agent output would make every new agent a core change — contradicting "[adding an agent means writing one adapter](Architecture-The-Orchestration-Boundary#agent-adapters)". The log format is also the most volatile part of an agent CLI, changing on that CLI's release schedule, so the code tracking it belongs in the module a contributor is expected to rewrite | 2026-08-07 |
| 34 | May the test suite require an installed agent CLI? | **No — no test requires an installed CLI, a real credential, or a network connection.** Adapter tests run against **recorded fixtures** committed to the repo, and a fixture holding a token or key is a secret in git rather than a test asset. A suite needing Gemini CLI installed and authenticated cannot verify the Gemini adapter on a CI runner or on a contributor using a different agent, so the tests that matter get skipped — and a skipped test is indistinguishable from a passing one on a green run. Fixtures also date what a CLI actually emitted, making a format change a reviewable diff. See [the suite installs nothing](Engineering-Standards#the-suite-installs-nothing) | 2026-08-07 |

---

## Design decisions

| # | Question | Decision | Date |
| --- | --- | --- | --- |
| 19 | Does Talos have a design system of its own? | **No — the platform is the design system.** Talos adopts Apple's semantic colors, macOS text styles, SF Symbols, standard spacing metrics, and system animation defaults, and defines no palette, type scale, spacing grid, motion curve, or icon set. A design language is a promise to hold contrast in two appearance modes, at two contrast settings, at every text size, against a material that samples what is behind it — Apple maintains that promise across OS releases and a second one here would be the first to fall behind. See [Design System: Foundations](Design-System-Foundations#the-platform-is-the-design-system) | 2026-08-07 |
| 20 | How does Talos get Liquid Glass? | **By inheriting it, never by applying it.** Standard SwiftUI components, window chrome, toolbars, sheets, sidebars, and controls only — no glass-effect modifier on a Talos view, no glass-effect container of Talos's own, no custom material or blur. Hand-placed glass layered on itself is the cheapest way to lose the [120 fps ProMotion budget](Vision-and-Principles#budgets-that-make-the-above-testable), and inherited glass degrades to solid surfaces under Reduce Transparency with nobody writing that path. See [Foundations](Design-System-Foundations#liquid-glass-is-inherited-never-applied) | 2026-08-07 |
| 21 | How is "text-size editing" met, given macOS has no Dynamic Type? | **Talos ships its own control** — View menu plus `⌘+` / `⌘-` / `⌘0`, 100%–200% in six steps, persisted across launches, with no fixed point sizes anywhere and every surface holding layout at 200%. macOS's own app-text-size setting does not reach all app text, so a gate resting on it could not be demonstrated — and a gate nobody can demonstrate is an opinion at review time. See [Foundations: Accessibility](Foundations-Accessibility#text-size) | 2026-08-07 |
| 22 | Which keys do what, given the ban on approve-by-Enter? | **A binding shortcut map in the SPEC**, with `↩` left unbound on irreversible and outward-facing approvals on every surface. A prohibition on one key is not a keyboard specification: without a positive map, one surface binds `↩` at write tier and the next binds nothing, and neither contradicts the ban. See [the shortcut map](Foundations-Interaction-and-Keyboard#the-shortcut-map) | 2026-08-07 |
| 23 | What voice does Talos write in? | **Plain operator, and never the first person.** Talos states what happened and what is true now; the agent's words always carry the agent's name. Voice is a boundary concern rather than a style one — a Talos that says "I" teaches exactly the [misreading](Architecture-The-Orchestration-Boundary#the-common-misreading) the architecture page exists to correct. See [Foundations: Content & Voice](Foundations-Content-and-Voice#talos-never-says-i) | 2026-08-07 |
| 24 | What does v1.0 commit to on localization? | **English only, every user-facing string externalized from day one** in a String Catalog, layouts tolerating +40% string growth, RTL deferred but not precluded. Retrofitting externalization touches every view; adding a language is a content job. The translation system is a [Root Talos Guideline](Talos-Guidelines#root-talos-guidelines), so it is compiled in and no session, user, or agent edits it. See [localization](Foundations-Content-and-Voice#localization) | 2026-08-07 |

Decisions 19–24 are [Root Talos Guidelines](Talos-Guidelines#root-talos-guidelines) — rank 1 of
the [authority order](Talos-Guidelines#authority-order), where the AI-editable column reads
`❌ Never`. [Self-improver](Sub-function-Self-improver) may propose changes to Editable Talos
Guidelines and Project Library content; it may never touch these.

---

## Process decisions

| # | Question | Decision | Date |
| --- | --- | --- | --- |
| 12 | Board structure? | GitHub Projects board with **spec-traceable fields**: Status, Release, Area, Sub-function, **Spec Page**, **DoD**, Priority, Estimate. Spec Page and DoD are what make spec-driven development auditable — an item implementing nothing in the spec needs justifying before it is built | 2026-08-07 |
| 13 | Backlog granularity? | **Epics with native GitHub sub-issues**, so progress rolls up and the board shows real hierarchy. Leaf issues follow **INVEST** — independent, negotiable, valuable, estimable, small, testable — which also makes each one a unit of work an agent can take on alone | 2026-08-07 |
| 14 | Where does the SPEC live? | This wiki, and it is the source of truth. A PR that changes described behavior updates the wiki in the **same PR**. See [the spec-driven workflow](Engineering-Standards#spec-driven-workflow) | 2026-08-07 |
| 15 | Are issues independent of the SPEC? | **No — never.** In INVEST, "Independent" means independent of *sibling issues*, so an issue can be picked up without waiting on another. Every issue is *dependent* on the SPEC: it opens with the wiki pages it implements, quotes the binding lines verbatim, and states its DoD criterion. An issue that would need an assumption instead carries a **SPEC GAP** block, and the gap is decided here before the issue is built | 2026-08-07 |
| 16 | Are CI, security, git, and skills config part of the backlog? | **Yes — as prioritized tickets, not as work done outside the board.** Repo configuration is product surface: the spec-guard check *is* how [DoD #11](MVP-Definition-of-Done) is enforced, and branch protection *is* what makes a required check meaningful. Configuration created off-board is configuration nobody reviewed against the SPEC | 2026-08-07 |
| 17 | What is built first? | **The Claude Skills.** Talos is a SPEC-driven project, so the first deliverable is the tooling that makes the SPEC enforceable by the agents doing the building — then SPEC governance (decide the open questions), then git protection and CI (make the rules enforceable), then the product. Building skills first means every later issue is implemented by an agent that already knows the constraints, instead of one reminded in review. See the [board](https://github.com/users/CalixtoTheBugHunter/projects/5) order | 2026-08-07 |
| 27 | How does an agent execute a board item? | **RIPER-5 — five declared modes, and Execute never starts without an approved Plan.** Research, Innovate, Plan, Execute, Review; the agent states the mode it is in and does not act outside that mode's mandate. A deviation found mid-Execute returns to Plan rather than being absorbed. Without the split, planning and coding happen in the same breath, so the plan is a description of code already written and nobody reviewed the approach while it was still reversible. See [RIPER-5](Engineering-Standards#riper-5-how-an-agent-executes-an-issue) | 2026-08-07 |
| 28 | What does the board's Status field mean? | **A one-directional state machine with a gate on every transition** — Backlog → Ready → In progress → In review → Done, with Blocked as a real destination reachable from any active state. An agent that hits a SPEC gap moves to Blocked and raises it; it never stays In progress and settles the open question by writing code. A Status that means "roughly how the author felt last week" is a field nobody consults, which is how traceability decays. See [the dev cycle](Engineering-Standards#the-dev-cycle) | 2026-08-07 |
| 29 | What is a review for? | **Refuting the change, not confirming it.** A reviewer verifies every acceptance criterion against the diff, that the tests fail if the specified behavior regresses, and every constraint page the change touches — plus step 4 of the loop. Reading the PR description checks the author's summary, written by the party least likely to find the flaw. See [review is adversarial by default](Engineering-Standards#review-is-adversarial-by-default) | 2026-08-07 |
| 30 | Which skills carry the dev cycle? | **Four workflow skills — `create-issue`, `execute-issue`, `review-pr`, `update-spec` — distinct from the constraint skills they run.** A workflow skill owns a transition in the [dev cycle](Engineering-Standards#the-dev-cycle) and is the entry point for it; a constraint skill guards one hard constraint and is invoked by whichever workflow skill is active. Collapsing the two makes every constraint skill re-specify the workflow, and a rule stated in five places drifts in four of them. See the [skills table](Contributing#if-you-contribute-with-an-ai-agent-use-the-skills) | 2026-08-07 |

---

## Build order

Decision 17 in full. The board is ordered this way deliberately, and the ordering is itself part of
the SPEC.

| | Phase | Why here |
| --- | --- | --- |
| 1 | **Claude Skills** | The skills encode the constraints. Everything built after them is built by an agent that already knows the orchestration boundary, the tier model, and the budgets. |
| 2 | **SPEC governance** | The open questions below are decided *before* the code that depends on them, so no implementation starts on an assumption. |
| 3 | **Git configuration** | Branch protection is what makes a required check meaningful. Without it, a check is a suggestion. |
| 4 | **CI + security** | spec-guard, the gates, secret scanning. The enforcement exists before the code it governs. |
| 5 | **Product** | Foundation → Project Library → adapter → pipeline → Safeguards → console → sub-functions → Monitor → a11y → release. |
| 6 | **Post-MVP** | Advisor and Self-improver, enabled by structure the MVP already built. |

---

## Open questions

Decisions not yet made. Each is a real fork, not a placeholder — they are listed so they get decided
deliberately rather than by whoever writes the code first.

| Question | Why it is still open | Blocks |
| --- | --- | --- |
| Guideline token-ceiling enforcement | Each guideline declares a ceiling. Does Talos truncate, drop context by priority, or refuse the session and tell the user? | Context assembly |
| Action-type taxonomy for allowlists | Allowlists are per project, per action type — so the exact set of action types is a public contract users configure against, and renaming one later breaks their config | Safeguards allowlist store |
| Board write conflicts | Talos and a human can move the same item. Last-write-wins, detect-and-ask, or Talos re-reads before every write? | Board connector |
| Session log format drift | Cost tracking parses Claude Code's own logs. What happens when a CLI update changes that format — fail loudly, or degrade to token-less sessions? | Monitor Screen |
| Enforcing the no-values rule in CI | [Decision 19](#design-decisions) makes a hex literal and a fixed point size defects, and [Foundations: Accessibility](Foundations-Accessibility#how-the-gate-is-checked) assigns both to the `lint` stage. But `lint` is SwiftLint plus SwiftFormat today, so this needs custom rules somebody writes — or it is review-only and the rule is an honor system | The a11y and lint CI stages |
| Window and navigation structure | Foundations settles how surfaces behave, not how many windows there are. One window with a sidebar, a window per project, or a document-style model? The answer changes what `⌘⌥→` moves between and what a notification reopens | Session Console, app shell |
