---
    type: Process
    title: Engineering Standards
    description: "How Talos is built, tested, reviewed and released: toolchain, CI, the spec-driven board and review rules."
    tags: [process, engineering, ci, board]
    timestamp: 2026-09-22
---
# Engineering Standards

How Talos is built, tested, reviewed, and released. These are **decisions, not suggestions** — CI
enforces most of them, and a PR that fails one is not merged.

This page exists because [Contributing](Contributing) tells you *what not to violate* while this
page tells you *how to work*.

---

## Toolchain

| Concern | Tool | Enforcement |
| --- | --- | --- |
| Unit + integration tests | **Swift Testing** | CI, required check |
| E2E / UI tests | **XCUITest** | CI, required check |
| Linting | **SwiftLint** | CI, warnings-as-errors |
| Formatting | **SwiftFormat** | CI runs `--lint`; developers autofix locally |

Swift Testing is chosen over XCTest for new code: its `@Test` / `#expect` style keeps a test
readable as a statement of the spec it verifies, which matters when the wiki is the source of truth
and tests are how a spec becomes checkable. XCTest remains acceptable only where XCUITest requires
it.

SwiftLint and SwiftFormat are configured at the repo root in `.swiftlint.yml` and `.swiftformat`.
Both are also wired as a pre-commit hook so failures surface before CI.

### Code comments explain the non-obvious, not the history

**A comment states a hidden constraint, an invariant, or a workaround that would surprise a
reader — never what a well-named identifier already says, and never why the change was made.** The
discussion behind a change, the issue or PR it closes, and the approach considered and rejected
belong to the commit and the PR description, which
[Conventional Commits](#conventional-commits) and
[issue traceability](#issues-are-never-independent-of-the-spec) already carry and keep current. A
comment repeating that history is a second copy neither `git log`, `git blame`, nor the board updates
when the thread moves — the same drift
[one rule, one page](Contributing#if-you-contribute-with-an-ai-agent-use-the-skills) names for the
wiki, arriving in the code instead.

An issue number, a PR reference, "TODO: revisit after X ships", a comment narrating the sequence of
edits that produced the current shape, or a comment restating the declaration's own name or signature
is a finding under this rule, not a style preference — as is any comment that could be deleted with
zero loss to a reader, whichever of the above it falls under. See
[Decision 70](Decision-Log#engineering-decisions) and
[Decision 76](Decision-Log#engineering-decisions).

**A plain `//` comment block directly beside a `///` doc comment is banned outright, regardless of
what either one says.** DocC never renders a `//` block — Xcode's Quick Help and a generated
documentation page show only the `///` one — so a `//` block sitting immediately before or after a
`///` block is never the right place for anything: it either duplicates what the doc comment already
says or should have been written inside it. A `// MARK:` block is exempt, since it is Xcode navigation
rather than documentation and is expected right beside a documented declaration. See
[Decision 77](Decision-Log#engineering-decisions).

A `///` doc comment is written for **DocC**, and follows its own convention: the first line is a
plain-text, one-sentence abstract — no links, no Markdown — of at most 150 characters; a blank `///`
line then separates it from any Discussion that follows. That length is not a style preference either;
it is [DocC's own writing guidance](https://github.com/swiftlang/swift-docc/blob/main/Sources/docc/DocCDocumentation.docc/writing-symbol-documentation-in-your-source-files.md)
for what an abstract should be.

**Enforcement is split, and the split is stated rather than left implicit.** A TODO/FIXME/XXX marker,
an issue or PR reference, the abstract's length, and a `//` block adjacent to a `///` block are checked
by [`comment-guard`](https://github.com/CalixtoTheBugHunter/talos/blob/main/tools/comment-guard/README.md)
in the `lint` job, because each is a fixed spelling, a count, or a structural adjacency — never a
judgement about what either comment says. Everything else this rule names — redundancy, restatement,
narrated history in free prose, and whether a comment was needed at all — is a judgement about
meaning, and stays enforced by
[`review-pr`](Contributing#if-you-contribute-with-an-ai-agent-use-the-skills).

### The suite installs nothing

**No test requires an installed agent CLI, a real credential, or a network connection.** Adapter tests
run against **recorded fixtures** — captured output of the real agent CLI, committed to the repo — and
a fixture holding a token, a key, or a session identifier is a secret in git rather than a test asset.

The rule is what makes an [agent adapter](Architecture-The-Orchestration-Boundary#agent-adapters) "the
easiest high-value contribution" true in practice rather than in principle. A suite that needs Gemini
CLI installed and authenticated cannot verify the Gemini adapter on a CI runner or on the machine of a
contributor who uses a different agent, so the tests that matter get skipped by whoever has the
shortest path — and a skipped test is indistinguishable from a passing one on a green run.

Fixtures also fix the format drift problem in the right place. An agent CLI changes its output on its
own release schedule, so a fixture is a dated record of what that CLI actually emitted, and updating
one is a reviewable diff showing exactly what changed.

**One opt-in lane is exempt, and only that lane.** A test may use a real CLI, credential, and network
when it is gated behind an environment flag and never runs in the default suite or CI — the case
[decision 99](Decision-Log#engineering-decisions) carves out for [DoD #5](MVP-Definition-of-Done#notes-on-the-harder-criteria)'s
live "opens a real PR" / "denies a real merge" proof, which needs a live agent session this rule
otherwise keeps out. A developer runs it locally with their own auth against a scratch repo and
[records the result on the item](Verification#the-result-is-recorded-not-asserted); the default `test`
stage still installs nothing, so hosted CI holds no token and the exemption widens nothing for any
other test.

### A scanner's self-test never commits its fixture whole

A secret scanner's own self-test is the one place a fixture legitimately needs to look like a real
credential — proving detection works requires a string the scanner's own rules would actually match.
That is not an exception to [the suite installs nothing](#the-suite-installs-nothing) above; it is the
same rule applied to a case that rule did not yet name.

**The finished secret-shaped string never appears as a single contiguous literal in any commit,
including one a later commit corrects.** It is assembled from non-matching parts at write time — the
same technique `Tests/TalosCoreTests/LogRedactionTests.swift` already uses for its own redaction
fixtures — so no snapshot of the repository's history, at any commit, contains the string a scanner
would flag.

This binds every commit, not only the current one, because a scanner — this repository's own or a
third party's — walks a pull request's full commit history rather than only its head. A literal
committed and then replaced still reads as a leak on every later scan, since the commit that
introduced it never stopped existing. See [decision 66](Decision-Log#engineering-decisions).

### CI pipeline order

```
lint (SwiftLint + SwiftFormat --lint + design-guard + codeowners-guard + pr-title-guard)
  → build
  → test (Swift Testing)
  → spec-guard (see below)
  → perf-budget
  → a11y (XCUITest)
```

**design-guard** is a step inside `lint`, not a stage of its own, so it adds no required status
check. It covers the two halves of the [no-values rule](Design-System#the-platform-is-the-design-system)
that SwiftLint's `custom_rules` structurally cannot: a bundled color asset, which is not a Swift
file, and a `swiftlint:disable` suppressing one of those rules without citing the decision that
permits it. Per [decision 56](Decision-Log#engineering-decisions).

Every stage is a required status check on `main`. The two unusual ones:

**spec-guard** greps the codebase for violations of
[the orchestration boundary](Architecture-The-Orchestration-Boundary) — model API hostnames, model
SDK imports, MCP client dependencies, API-key-shaped strings. This is the automation of
[MVP Definition of Done](MVP-Definition-of-Done) item 11. It is a required check because that item
is the one the whole architecture rests on, and it is the one most likely to be violated by a
well-meaning PR.

**perf-budget** and **a11y** assert the
[budgets](Vision-and-Principles#budgets-that-make-the-above-testable) and the
[accessibility gates](Essential-Tools#accessibility). They are release gates, so they are checks
rather than a review checklist.

Neither stage covers every gate, because a hosted runner cannot assert all of them — a GitHub-hosted
macOS runner is not a ProMotion display, and whether a surface is *comprehensible* under VoiceOver is a
judgement rather than an assertion. Per [decision 49](Decision-Log#engineering-decisions), what is left
over is a **documented manual pre-release check** with its measured values recorded, and
[Verification](Verification) owns that list. A gate no runner can assert is still a gate; left
undocumented it becomes the one nobody checks.

### Workflow hardening

The release workflow holds signing and notarization credentials, which makes every workflow file a
supply-chain surface rather than only a CI concern. Six rules, per
[decision 68](Decision-Log#engineering-decisions), enforced by `workflow-hardening-guard` as a **step
inside `lint`**, the same way `codeowners-guard` and `pr-title-guard` are — adding no seventh required
status check, per [decision 64](Decision-Log#engineering-decisions)'s precedent that a check of this
kind widens no required-context gap:

- **Every workflow declares `permissions:` at the top level**, explicit rather than inherited, and it
  grants no more than `contents: read`.
- **Anything beyond `contents: read` is granted per job**, never at the workflow level, so a widened
  permission is visible on the job that needs it rather than ambient across every job in the file.
- **Every action not local to this repository (`uses: owner/repo@...`) is pinned to a full 40-character
  commit SHA**, never a tag or a branch — a tag is mutable at the publisher's discretion and a pin is
  only a pin if it cannot move.
- **A trailing comment on the same line records the human-readable version** (`# v7.0.1`), so the pin
  stays reviewable without resolving the SHA by hand.
- **No workflow triggered by a fork pull request reads a `secrets.*` context.** A fork PR's workflow
  run does not have the base repository's secrets in the first place on `pull_request`, and this rule
  is what keeps a future edit from switching the trigger to one that would.
- **`pull_request_target` is not used**, unless the step immediately beside it carries a comment
  stating why checking out untrusted fork content together with the base repository's secrets is safe
  in that specific case.

**What is binding is the ruleset just above, not any specific workflow file's contents at the time this
was written.** A signing secret does not yet exist anywhere in this repository's workflows; the rule
that scopes one to the release workflow only is enforced going forward; the release
workflow itself, and where it should live, is [#120](https://github.com/CalixtoTheBugHunter/talos/issues/120).

---

## Git conventions

### Branching

`main` is protected and always releasable. Work happens on short-lived branches:

```
feat/<short-slug>      fix/<short-slug>      chore/<short-slug>
docs/<short-slug>      spec/<short-slug>
```

### Protection rules on `main`

- No direct pushes. No force-push. No branch deletion.
- Pull request required, with **1 approval**.
- All required status checks green.
- **Linear history** — squash-merge only. Merge commits and rebase-merge are disabled.
- Conversation resolution required before merge.
- **Signed commits and signed tags required.**
- **A new commit dismisses an existing approval**, per [decision 48](Decision-Log#process-decisions).
- **A code owner's approval is required on the high-risk paths**, per
  [decision 62](Decision-Log#process-decisions).

Signing is required rather than optional because Talos is an unsandboxed app that spawns processes
on a developer's machine and is distributed as a notarized binary. Provenance of what went into
that binary is part of the security story, not paperwork.

Dismissal on push follows from what [an approving review claims](#review-is-adversarial-by-default):
that *someone tried to break the change and could not*. That claim is made about a diff, so a diff
that has changed since carries an approval nobody gave it.

**The repository owner is not bound by the list above and may merge or push directly at any time.**
That is stated here rather than left implicit, per
[decision 46](Decision-Log#process-decisions): the owner has standing write access, so a list written
as an absolute would describe a gate the owner steps around routinely — and a rule page a reader knows
to be untrue in one line teaches that the other lines are negotiable too.

What a bypassed merge skips is the **reviewer**, and nothing else. The
[spec-driven loop](#spec-driven-workflow) still applies including step 4, the commit still needs a
[Conventional Commit](#conventional-commits) title because the changelog is generated from it, and the
change still traces to a [board item](#the-dev-cycle). An unreviewed change that contradicts the wiki
is the same defect it would have been inside a PR — found later, by someone with less context. Bypass
is for when the gate has nobody to staff it, not for when the change is inconvenient to defend.

Code-owner review is the only rule above scoped to a **path** rather than to the branch. A ruleset's
conditions match refs, so the scoping lives in `.github/CODEOWNERS` and that file is the list; what
earns a path a place on it is that a mistake there is unrecoverable rather than merely annoying — the
[Safeguards gate](Safeguards-and-Autonomy), the
[layer that spawns processes](Architecture-The-Orchestration-Boundary#only-the-adapter-layer-spawns-a-process),
secret handling, the credentials a release holds, the skills every agent contributes through, the
`spec-guard` [check](#ci-pipeline-order) that enforces [DoD 11](MVP-Definition-of-Done#checklist), and,
per [decision 63](Decision-Log#process-decisions), **the files that carry this list itself** —
`.github/CODEOWNERS`, and `docs/github/`, home to the ruleset config of record and the script that
verifies it against what is actually enforced. A mistake in either is unrecoverable the same way: it
disables the scoping (or the requirement) for every other path on this list, silently, with no code
owner seeing the diff.

Its reach is narrower than the rule reads, and that is stated here for the same reason the owner's
exemption is. The owner is a standing bypass actor and GitHub does not permit approving one's own pull
request, so on a PR the owner authors this gate is met by bypass. It binds outside contributors, and on
the owner's own changes it marks which paths are worth a second pair of eyes rather than compelling
one.

### Conventional Commits

Commit messages — and therefore squash-merge PR titles — follow
[Conventional Commits](https://www.conventionalcommits.org/), validated in CI:

```
<type>(<scope>): <subject>

feat(safeguards): add never-allowlistable action registry
fix(monitor): correct token parsing for resumed sessions
docs(wiki): document the message flow through the agent CLI
```

| Type | Use for |
| --- | --- |
| `feat` | A new capability |
| `fix` | A bug fix |
| `docs` | Documentation and wiki/SPEC changes |
| `chore` | Tooling, config, dependencies |
| `perf` | Performance work |
| `refactor` | Behavior-preserving restructuring |
| `test` | Tests and test infrastructure |
| `build` | Build system, packaging, signing |
| `ci` | CI configuration |

Scopes match the board's Area field: `core`, `session`, `safeguards`, `project-library`, `monitor`,
`ui`, `a11y`, `adapter`, `ci`, `security`, `spec`, `skills`.

Breaking changes use `!` (`feat(core)!: …`) and a `BREAKING CHANGE:` footer.

The format is enforced because `CHANGELOG.md` is generated from it. It is not a style preference —
it is the input to the release pipeline.

---

## Releases

Releases are **tag-driven**. Pushing a semver tag runs the pipeline; nothing is built by hand.

```
git tag -s v1.0.0-alpha.1 -m "v1.0.0-alpha.1"
git push origin v1.0.0-alpha.1
```

That triggers:

```
build (release, arm64)
  → codesign with Developer ID
  → notarize + staple
  → package DMG
  → generate CHANGELOG from Conventional Commits
  → create GitHub Release with the DMG attached
  → bump the Homebrew cask
```

Versioning is semver. Pre-1.0 milestones use `-alpha.N` / `-beta.N`. Signing credentials live in
GitHub Actions secrets and never in the repository — consistent with the
[secrets rule](Technology-and-Distribution): macOS Keychain on a developer machine, encrypted
secrets in CI, never on disk in plain text and never in `.talos/`.

---

## Spec-driven workflow

Talos is a spec-driven project, and this is the loop:

```
1. The change is described in the wiki first, or the wiki already covers it.
2. A board item links to the wiki page it implements and the DoD criterion it advances.
3. The PR references both, and its tests assert the spec's stated behavior.
4. If the implementation reveals the spec is wrong, the SPEC is updated in the
   same PR — never silently diverged from.
```

Step 4 is the one that gets skipped. When the wiki and the code disagree, **the wiki wins and the
code is a bug** — so a PR that discovers a genuinely wrong spec must fix the spec, not work around
it. A code change that quietly contradicts the wiki is a defect even when it works.

Every board item on the [project board](https://github.com/users/CalixtoTheBugHunter/projects/5)
carries a **Spec Page** field and a **DoD** field for exactly this reason: an item that implements
nothing in the spec, or advances no criterion, is an item that needs justifying before it is built.

### Issues are never independent of the SPEC

Leaf issues follow **INVEST**, and one letter needs stating explicitly because it is read wrong by
default. **Independent means independent of *sibling issues*** — you can pick one up without waiting
on another. It does **not** mean self-contained. Every issue is *dependent* on the SPEC:

- It opens with the wiki pages it implements, and why each one binds it.
- It quotes the binding lines **verbatim**, so nobody has to trust a paraphrase.
- Its acceptance criteria trace to those lines rather than to someone's judgement.
- Where the SPEC does not cover something, the issue carries a **SPEC GAP** block instead of an
  assumption, and the gap is decided in the [Decision Log](Decision-Log) before the issue is built.

An issue that restates the spec in its own words is a second source of truth, and second sources of
truth drift. Cite and quote instead.

### How an issue is authored: INVEST

Authoring is a gated step, not a note-taking one. A leaf issue is created by the
[`create-issue` skill](Contributing#if-you-contribute-with-an-ai-agent-use-the-skills) and it does
not reach the board without the Spec Page and DoD fields filled, the binding SPEC lines quoted
verbatim, and every INVEST letter satisfied — with `Independent` read as above. An issue that would
need an assumption carries a **SPEC GAP** block and goes to the [Decision Log](Decision-Log) before
it is built, never to the implementer's judgement.

An unauthored issue is cheap to file and expensive to build: the cost of a missing Spec Page is paid
by whoever picks the item up, at the point where they have to guess what the SPEC meant, and their
guess ships.

### The gate fires at creation

**Filing the issue and placing it on the board with every field set is one act, and the gate fires
on it.** There is no legal intermediate state where a Talos issue exists unauthored — not a draft
in the repository, not a board item with blank fields, not a placeholder to be filled in later.

Splitting the act is how the gate gets bypassed without anyone deciding to bypass it. An issue
filed now and added to the board tomorrow was authored by whoever added it, working from a title,
and the Spec Page they invent then is the guess this section exists to prevent. The gate is cheap
while the author still has the SPEC page open, and expensive at every later moment.

### The board's field set

Every item on the [project board](https://github.com/users/CalixtoTheBugHunter/projects/5) carries
these fields. **Status**, **Spec Page**, and **DoD** are the load-bearing three — the first is the
[dev cycle](#the-dev-cycle), and the other two are what make spec-driven development auditable.

| Field | Values | Required on |
| --- | --- | --- |
| **Status** | Backlog · Ready · In progress · In review · Blocked · Done | Every item |
| **Priority** | P0 blocks MVP · P1 needed for MVP · P2 nice to have | Every item |
| **Release** | 1.0.0-alpha · 1.0.0 · Post-MVP | Every item |
| **Area** | The twelve areas the [commit scopes](#conventional-commits) map to | Every item |
| **Spec Page** | The wiki pages the item implements | Every item |
| **DoD** | The [MVP DoD](MVP-Definition-of-Done) criteria advanced, or a stated justification for none | Every item |
| **Sub-function** | Assistant · Automator · Advisor · Self-improver · Shared | Items scoped to one |
| **Size** | XS · S · M · L · XL — the INVEST `small` letter, made reviewable | Leaf issues |
| **Estimate** | **Whole days**, and a leaf over 3 is not small enough to be a leaf | Leaf issues |

**Size and Estimate are the `small` letter of [INVEST](#issues-are-never-independent-of-the-spec),
which is otherwise unmeasurable.** They stay blank on an epic, whose size is its sub-issues. A leaf
estimated above three days is the signal to split it rather than a number to record: `small` with
no ceiling is taste, and a letter enforced by taste is enforced differently by every author.

Labels mirror the fields rather than adding to them — `type:` for the kind of work, `P0`/`P1`/`P2`,
`area:`, `fn:`, and `release:` — because a label is what GitHub search and the issue list filter on
while a board field is not. **A label that disagrees with its field is a defect in the item**, and
the duplication is only safe while something checks it. Every item also carries the
[milestone](#releases) for its release.

### Epics are authored too, against a different list

An epic exists to group sub-issues, so [INVEST](#issues-are-never-independent-of-the-spec) does not
apply to it — a letter like `small` is meaningless on a container, and an epic's independence is a
property of its leaves. What does apply is the part that has nothing to do with size:

- **A Spec Page**, always. An epic implementing no part of the SPEC is a folder, not a board item.
- **A DoD criterion**, or the same stated justification a leaf owes when it advances none.
- **Sub-issues linked as GitHub sub-issues**, so progress rolls up rather than being narrated.
- **A goal, and the condition under which the epic is done** — not the union of its leaves'
  criteria, because an epic that is only its leaves needed no epic.
- **No Size and no Estimate.** An epic's size is its sub-issues, and a number here competes with
  them.

An epic with no Spec Page is where traceability breaks quietly rather than loudly: its leaves each
cite the SPEC, the roll-up looks complete, and nothing records what the group as a whole was for —
so the first person to ask whether the epic is still worth finishing has nothing to read.

### Configuration is backlog work

Skills, CI workflows, security configuration, and git protection are **tickets on the board**, not
setup done on the side. They are product surface: the spec-guard check *is* how
[DoD #11](MVP-Definition-of-Done) is enforced, and branch protection *is* what makes a required check
meaningful. Configuration created off-board is configuration nobody reviewed against the SPEC.

### Build order

The board is ordered deliberately — **skills first**. The full order and its reasoning are in the
[Decision Log](Decision-Log#build-order). The short version: build the tooling that makes the SPEC
enforceable, decide the open questions, make the rules enforceable, *then* write the product.

---

## The dev cycle

The board's **Status** field is a state machine, not a set of labels. An issue moves through it in
one direction — with a single named exception, the failed-review edge below — and every transition
has an owner and a gate.

| Status | What is true while an issue sits here | Moved out by | Gate to leave |
| --- | --- | --- | --- |
| **Backlog** | Authored against the SPEC. Not scheduled. | Human | Spec Page and DoD filled, binding lines quoted, INVEST holds |
| **Ready** | Scheduled, unclaimed, and buildable as written | Implementing agent | Nothing in it is still a SPEC gap |
| **In progress** | Claimed. A branch exists. RIPER-5 is running. | Implementing agent | Plan approved and executed, tests green, the change [functionally verified by a human](#a-human-verifies-the-change-before-it-advances), SPEC fixed in the same PR if it was wrong |
| **In review** | PR open, referencing the item, the wiki page, and the DoD criterion | Reviewer | Adversarial review passed and the change [functionally verified by a human](#a-human-verifies-the-change-before-it-advances) before it closes — see below. Findings against it send the item [back to In progress](#a-failed-review-returns-the-item-to-in-progress) |
| **Blocked** | A SPEC gap or an unmet dependency stops the work | Human | The gap is decided in the [Decision Log](Decision-Log) |
| **Done** | Merged, and its acceptance criteria were *verified* rather than asserted | — | — |

**Blocked is a real destination, not a failure to try harder.** An agent that hits a SPEC gap moves
the item to Blocked and raises the gap; it does not stay In progress and decide the open question by
writing code. The states exist so the board answers "what is true about this work right now" without
anyone reading the diff — a board where Status means "roughly how the author felt last week" is a
board nobody consults, and traceability decays into fields nobody trusts.

#### A failed review returns the item to `In progress`

**A review that produces findings moves the item back to `In progress` — the one backwards edge in
this machine, and the only one.** Everything that row asserts is still true: the item is claimed, the
branch exists, and RIPER-5 is running again, because
[a fix is a new Plan and a new Execute](#riper-5-how-an-agent-executes-an-issue). Its gate to leave is
already what the findings reopened.

The two alternatives each cost something this one does not.

- **`Blocked`** is for a SPEC gap or an unmet dependency, and its gate to leave is that the gap is
  decided in the [Decision Log](Decision-Log). Routing ordinary findings there makes one state mean
  two things and blunts the signal Blocked exists to raise. A gap *found during review* still goes to
  Blocked — that is the gap, not the findings.
- **Staying in `In review`** leaves the board unable to distinguish "waiting for a reviewer" from
  "failed, being fixed", which is exactly the decay this section warns about.

Per [decision 44](Decision-Log#process-decisions) this refines
[decision 28](Decision-Log#process-decisions) rather than reversing it: the machine is one-directional
except here. A named exception is enforceable; an unnamed one becomes a habit of moving items
backwards whenever it is convenient.

### Closing an item is the authoring gate run backwards

**An item reaches Done criterion by criterion, and the
[`create-issue` skill](Contributing#if-you-contribute-with-an-ai-agent-use-the-skills) closes it
against the list it wrote.** Each acceptance criterion is named, and against each one either the
evidence that met it or the reason it no longer applies. A criterion that cannot be evidenced is
not met, and an item with an unmet criterion does not close — it goes back, or the criterion is
struck with a reason recorded on the item.

This is the same skill that authored the criteria, deliberately so: the author is the only party
who knows what each criterion was *for*, and a criterion whose point has been forgotten is met by
whatever the diff happens to do. It does not replace the
[adversarial review](#review-is-adversarial-by-default) — that is a reviewer refuting a PR against
the diff, and this is an author confirming an item against its own list. An item can pass review
and still have a criterion nobody checked, because review reads the change and this reads the
ticket.

"Done" asserted in a closing comment is the failure mode. It is indistinguishable from "Done"
verified, it is written by the party least motivated to find the gap, and it is the point where a
board stops being a record of what the SPEC asked for and becomes a record of what people said.

### Closing an epic: the `review-epic` fast path

An epic's leaves each already passed [closing an item](#closing-an-item-is-the-authoring-gate-run-backwards)
and [adversarial review](#review-is-adversarial-by-default) individually — full evidence, verified
once per leaf. Re-deriving that evidence a second time at the epic level pays for the same proof
twice for no new claim: the leaves' criteria were never the epic's own. What an epic adds, per
[§ Epics are authored too](#epics-are-authored-too-against-a-different-list), is a **goal and a done
condition** distinct from the union of its leaves — and that is the only thing closing an epic newly
asserts.

`create-issue` still owns the `In review` → `Done` transition. When the item being closed is an
epic, it runs `review-epic`, which checks three things and nothing more:

1. **Every linked sub-issue is `Done`** on the board — not merely closed on GitHub, since a closed
   issue and a `Done` board item are not the same claim.
2. **The epic's own done condition, verified against the Spec Pages it cites** — not the leaves'
   criteria restated, because the leaves already passed that gate under their own name.
3. **A smoke test for regression** — a quick, live check (a green run on the required checks, a
   config value read back from the system it configures) rather than a full re-review, because the
   leaves' own reviews already attempted to break the change; this step only confirms nothing has
   drifted since.

A gap found at any of the three sends the item back — to `In progress` if a check fails, to
`Blocked` if the epic's done condition turns out to be a SPEC gap nobody caught. `review-epic` is a
delegate `create-issue` runs for this one input shape, the same way a workflow skill runs a
constraint skill for the diff shape it matches — it does not own a transition of its own, and
closing a leaf issue never runs it.

### RIPER-5: how an agent executes an issue

An agent implementing a board item works in **five declared modes** and never acts outside the
mandate of the mode it is in. It states which mode it is entering.

| Mode | Mandate | Forbidden in this mode |
| --- | --- | --- |
| **Research** | Read the SPEC pages the issue cites, the issue's own criteria, and the existing code | Proposing anything, or writing anything |
| **Innovate** | Surface the options and their trade-offs against the SPEC | Choosing one, or writing code |
| **Plan** | One numbered, file-by-file plan, each step traced to a SPEC line or an acceptance criterion | Writing code |
| **Execute** | Implement the approved plan exactly, step by step | Any deviation, however small, and any unrequested improvement |
| **Review** | Verify the result against the plan, the acceptance criteria, and every constraint page touched | Fixing what it finds — a fix is a new Plan and a new Execute |

**Execute never starts without an approved Plan, and a deviation discovered mid-Execute stops the
work and returns to Plan.** The failure mode this exists to prevent is the agent that reads three
lines of a ticket and starts editing: it plans and codes in the same breath, so the plan is a
post-hoc description of what it already wrote, and no human ever reviewed the decision while it was
still a decision. Separating the modes makes the expensive step — choosing an approach — reviewable
before it is expensive to undo.

Research is not optional and not partial. Per the [loop](#spec-driven-workflow), step 1 happens
before the first edit; RIPER-5 is how that step is made auditable rather than assumed.

### Review is adversarial by default

A reviewer's job is to try to **refute** the PR, not to confirm it. Three things are checked by
inspection rather than by trusting the description:

1. **Every acceptance criterion** on the issue — met in the diff, not claimed in the PR body. A
   checked box with no code behind it is the defect.
2. **The tests** — they assert the SPEC's *stated behavior*, and they fail if the behavior regresses.
   A test that passes against both the specified and the unspecified behavior verifies nothing.
3. **Every constraint page the change touches**, in the order
   [Contributing](Contributing#before-you-write-code-read-the-constraints) lists them, plus the
   [spec-driven loop's step 4](#spec-driven-workflow) — if code and wiki now disagree, the wiki was
   fixed in this PR or the PR is not mergeable.

An approving review is a claim that someone tried to break the change and could not. A review that
only reads the PR description checks the author's summary, not the author's work — and the summary
is written by the party with the least incentive to find the flaw.

### Who reviews

**An agent's review is a self-check, not the [1 approval](#protection-rules-on-main) the protection
rules require.** An agent contributing to Talos runs under the maintainer's own credentials, so its
approval is the author's approval under another name — and the claim an approving review makes, that
*someone tried to break the change and could not*, is not one the party that wrote the change can make
about itself.

This does not make the agent review worthless; it makes it early. Findings are cheapest to fix before
a human reads the diff, so [`review-pr`](Contributing#if-you-contribute-with-an-ai-agent-use-the-skills)
produces a verdict and a findings list, states plainly that it is not the required approval, and leaves
the gate where a human stands. Per [decision 43](Decision-Log#process-decisions), an agent that claimed
otherwise would be reporting a gate as passed that nobody staffed.

On a repository with one maintainer this locates the gate rather than removing it. The maintainer may
[merge without a second reviewer](#protection-rules-on-main) — and does so knowingly, rather than
because a skill said the review had passed.

### A human verifies the change before it advances

An [agent's review is a self-check](#who-reviews), and the [required checks](#ci-pipeline-order) assert
only what a hosted runner can. Neither exercises the running change the way a person using it would —
[decision 80](Decision-Log#foundational-decisions) is a session-completion bug that passed a green
suite and the agent's own review and surfaced only under manual testing. So a change is **functionally
verified by a human before it advances**, and this gate sits on the two forward transitions where the
change would otherwise proceed unexercised: leaving `In progress` (before a commit, a push, or a PR)
and leaving `In review` (before the item closes to `Done`).

The order is fixed, and the agent's own work comes first because it is cheapest to do first:

1. **The agent completes its [Review](#riper-5-how-an-agent-executes-an-issue) self-check** — against
   the plan, the acceptance criteria, and every constraint page touched.
2. **The agent then exercises the item's acceptance criteria against the change.** Where the change is
   observable by running the app, that is running it and driving the criteria; where it is not — a
   skills, CI, or docs change — it is a regression check and a simple test proportional to the change.
   An agent that cannot launch the app states that as a blocker rather than skipping the step.
3. **The workflow pauses and hands the human concise test guidance** — what changed, and the few steps
   to exercise it — then waits. It does not commit, push, open a PR, or close the item until the human
   has confirmed the change against the running result.

**Steps 2 and 3 cover the sad paths, not only the happy one.** For every criterion exercised, the
run where the thing works is named *and* the runs where it is absent, declined, or failing are —
an empty or declared-absent state, a denial at [the gate](Safeguards-and-Autonomy#the-gate-fails-closed),
an error the surface has to report. This is
[the five states every surface owes](Foundations-States-and-Feedback#the-five-states-every-surface-owes)
asked of the verification rather than of the code, and it is aimed at the specific thing an agent's
own pass is worst at: an agent drives the path it built and finds it working, because the failing
path is the one it did not think of while building. Where a criterion genuinely has no sad path, the
guidance says so, rather than leaving the human to notice the omission and wonder whether it was
deliberate. It stays inside the short-guidance rule below — a happy path and its one or two failing
counterparts, not an enumeration of everything that could go wrong.

Two things this gate is not, and each names the failure it exists to prevent:

- **It is not the [reviewer approval](#who-reviews).** That is a human reading the diff to refute it;
  this is a human running the change. One maintainer meets both, but they are different acts, and
  [decision 46](Decision-Log#process-decisions)'s owner bypass covers the reviewer, not this — **this
  gate binds every contributor, the owner included**, because it is the only point at which the change
  is run by a person at all.
- **It is not asserted, it is recorded.** Per
  [Verification § The result is recorded, not asserted](Verification#the-result-is-recorded-not-asserted),
  the one-line outcome — what was tested, the result, and the date — is written onto the item, not
  summarized as "verified". A pause nobody can later see happened is a pause that quietly stops
  happening.

The guidance stays short for the reason [Verification](Verification#the-manual-half)'s own manual list
does: a twelve-step script is skimmed by the third item, and a skimmed check is
[indistinguishable from a passing one](#the-suite-installs-nothing).

### Approving a partial change

**A PR that meets most of its criteria may be approved, provided the reviewer names every unmet
criterion and links a follow-up board item for each.** The link is the condition and not a courtesy: an
unmet criterion with no item behind it is simply unmet, and
[an item with an unmet criterion does not close](#closing-an-item-is-the-authoring-gate-run-backwards).
The follow-up is [authored like any item](#how-an-issue-is-authored-invest), so the criterion survives
as a gated ticket instead of as a sentence inside a merged review.

The cost is real and is stated rather than hidden: this is the mechanism by which "we'll do it in the
next PR" becomes never, and it puts a scope decision in the reviewer's hands. Two limits contain it:

- **The item does not reach `Done`.** [Decision 40](Decision-Log#process-decisions) closes an item
  criterion by criterion and this changes nothing about that gate — a merged PR with a deferred
  criterion leaves its item open.
- **Some criteria are never deferrable.** A criterion carrying a
  [hard constraint](Contributing#before-you-write-code-read-the-constraints), a release gate
  ([#9 and #10](MVP-Definition-of-Done#notes-on-the-harder-criteria)), or a
  [Safeguards](Safeguards-and-Autonomy) behavior is met in the PR or the PR does not merge. Those are
  "rejected rather than negotiated", and a follow-up issue does not negotiate them.

Deferring is not the same as **striking** a criterion, which removes it from the item and is an
authoring act with a reason recorded, per
[§ Closing an item](#closing-an-item-is-the-authoring-gate-run-backwards). A reviewer defers; only the
item's author strikes.
