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

### CI pipeline order

```
lint (SwiftLint + SwiftFormat --lint)
  → build
  → test (Swift Testing)
  → spec-guard (see below)
  → perf-budget
  → a11y (XCUITest)
```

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

Signing is required rather than optional because Talos is an unsandboxed app that spawns processes
on a developer's machine and is distributed as a notarized binary. Provenance of what went into
that binary is part of the security story, not paperwork.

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

### Configuration is backlog work

Skills, CI workflows, security configuration, and git protection are **tickets on the board**, not
setup done on the side. They are product surface: the spec-guard check *is* how
[DoD #11](MVP-Definition-of-Done) is enforced, and branch protection *is* what makes a required check
meaningful. Configuration created off-board is configuration nobody reviewed against the SPEC.

### Build order

The board is ordered deliberately — **skills first**. The full order and its reasoning are in the
[Decision Log](Decision-Log#build-order). The short version: build the tooling that makes the SPEC
enforceable, decide the open questions, make the rules enforceable, *then* write the product.
