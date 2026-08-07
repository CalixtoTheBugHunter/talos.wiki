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

---

## Engineering decisions

| # | Question | Decision | Date |
| --- | --- | --- | --- |
| 9 | Test and lint toolchain? | **Swift Testing** + **SwiftLint** + **SwiftFormat**, with XCUITest for E2E. Chosen over XCTest-only because a `@Test` reads as a statement of the spec it verifies; chosen over Apple's `swift-format` alone because SwiftLint's correctness rules earn their configuration cost. See [Engineering Standards](Engineering-Standards#toolchain) | 2026-08-07 |
| 10 | Commit and release convention? | **Conventional Commits**, squash-merge only, linear history, signed commits and tags, **tag-driven** release to notarized DMG + Homebrew cask. The commit format is the input to the generated changelog, not a style preference. See [Engineering Standards](Engineering-Standards#git-conventions) | 2026-08-07 |
| 11 | How is the orchestration boundary enforced? | A **spec-guard** CI check greps for model API hostnames, model SDK imports, MCP client dependencies, and API-key-shaped strings. Automates [MVP DoD](MVP-Definition-of-Done) item 11 as a required check, because that item is what the architecture rests on and is the easiest to violate accidentally | 2026-08-07 |
| 18 | Which part of Talos may spawn a subprocess? | **Only the [agent adapter layer](Architecture-The-Orchestration-Boundary#only-the-adapter-layer-spawns-a-process)** — concretely the `TalosAdapters` module. Confining spawning to one module makes [MVP DoD](MVP-Definition-of-Done) item 11 checkable by the compiler and not only by grep, and keeps the [stop guarantee](Safeguards-and-Autonomy#rules) enforceable in one place. Stated here as a layer rather than a module name so a Swift-level rename cannot make the SPEC wrong; the module name is fixed by the module-boundary board item | 2026-08-07 |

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
| Onboarding when a project has no Spec Drive | Every project MUST have one, but a user's first project usually will not. Does Talos refuse, scaffold a GitHub Wiki, or run degraded and nag? | Project onboarding flow |
| Guideline token-ceiling enforcement | Each guideline declares a ceiling. Does Talos truncate, drop context by priority, or refuse the session and tell the user? | Context assembly |
| Action-type taxonomy for allowlists | Allowlists are per project, per action type — so the exact set of action types is a public contract users configure against, and renaming one later breaks their config | Safeguards allowlist store |
| Board write conflicts | Talos and a human can move the same item. Last-write-wins, detect-and-ask, or Talos re-reads before every write? | Board connector |
| Session log format drift | Cost tracking parses Claude Code's own logs. What happens when a CLI update changes that format — fail loudly, or degrade to token-less sessions? | Monitor Screen |
