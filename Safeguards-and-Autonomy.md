---
    type: Feature Spec
    title: "Safeguards & Autonomy"
    description: "Tiered, deny-by-default autonomy and the gate that makes running autonomous agents on real work safe."
    tags: [mvp, safety, autonomy]
    timestamp: 2026-09-22
---
# Safeguards & Autonomy

Autonomy in Talos is **tiered and deny-by-default**. This is the layer that makes an orchestrator
of autonomous agents safe to run on real work.

Talos runs [unsandboxed](Technology-and-Distribution#why-unsandboxed-is-safe-here) because it must
spawn agent CLIs. That means restraint is Talos's job, not the OS's. This page is that job.

---

## Tiers

| Tier | Actions | Default |
| --- | --- | --- |
| **Read** | Read files, search, read board, read logs, read monitoring, local analysis | ✅ Always allowed, never prompts |
| **Write** | Edit files, commit, move/create board items, edit specs, write config | ⚠️ Denied unless the user allowlisted that action for that project |
| **Irreversible / outward-facing** | Push to a protected branch, merge a PR, deploy, delete anything, anything that spends money, anything that sends data to a third party | 🛑 **Always** requires in-the-moment approval. **Not allowlistable. Ever.** |

[Assistant](Sub-function-Assistant) runs at read tier by default.
[Automator](Sub-function-Automator) runs at write tier, deny-by-default.

---

## Action classification

The table above specifies **tiers**, not a complete list of actions. So every action type the gate
sees carries a classification, and there is one rule for the case where it does not:

> **Classification defaults to the most restrictive tier when a call is unrecognized — never to
> read.**

An unrecognized call is therefore treated as **irreversible / outward-facing**: it always requires
in-the-moment approval and it can never be allowlisted. The
[never-allowlistable list](#what-is-never-allowlistable) already ends on the same principle — "**Any
action against a system not declared in `connectors.yaml`**" is this rule applied to an unrecognized
*target* rather than an unrecognized *action*.

Two consequences, both testable:

- **A new action type is classified explicitly, in code, with a test.** An action type that reaches
  the gate without one is a defect, not a default.
- **The friction is the forcing function.** The way to stop prompting on an action is to classify it
  deliberately — never to leave it unclassified and let it fall through.

The **set** of action types is [the taxonomy below](#the-action-type-taxonomy), and this rule is what
keeps that set safe to extend: anything outside it is gated at the top tier instead of waved through.
A complete taxonomy does not retire the rule — the taxonomy is what Talos knows today, and the rule
is what happens the first time an agent calls something it does not.

Defaulting the other way fails silently, which is what makes it worth a rule. An action
misclassified as read tier does not error, does not log a denial, and does not prompt — it simply
runs, and the first evidence is the thing it did. Deny-by-default only holds if the *unknown* case is
denied too.

---

## The action-type taxonomy

Allowlists are [per project, per action type](#rules), so an action type is not an internal enum —
it is a **name a user has written into `.talos/` and expects to keep meaning what it meant.** That
makes the set a public contract, and the contract is versioned: this is **`taxonomy: 1`**.

Every type carries a **default tier**, which fixes its allowlistability: read tier never prompts,
write tier is allowlistable per project, and irreversible tier is
[**not allowlistable, ever**](#tiers). 🔒 marks a type carrying one of the
[never-allowlistable](#what-is-never-allowlistable) items — those are pinned, and no later decision
can lower them.

### Naming and matching

Names are `domain.verb`, lowercase and dotted, with an optional qualifier segment — `file.read`,
`git.commit`, `git.push.protected`, `board.item.move`. The qualifier is what allows a narrower case
to be split out of a broader one later.

> **Matching is exact string equality. The dots are not a hierarchy, and no allowlist entry is ever
> a prefix, a wildcard, or a pattern.**

An allowlist on `git.push` therefore does **not** match `git.push.protected`. This is the point of
stating it: prefix matching is how an irreversible action becomes allowlistable without anyone
editing the [never-allowlistable list](#what-is-never-allowlistable), and a taxonomy with
hierarchical names invites exactly that shortcut.

### Read tier

| Action type | What it covers |
| --- | --- |
| `file.read` | Read a file in the project |
| `file.search` | Search the project's contents |
| `git.read` | Status, log, diff, blame — anything that mutates nothing |
| `board.read` | Read board items and their state |
| `spec.read` | Read the [Spec Drive](Project-Library#spec-drive) |
| `config.read` | Read `.talos/` |
| `connector.read` | Read from a declared system — logs, monitoring, CI status |
| `analysis.local` | Analysis Talos performs over content it already holds |

`analysis.local` is deliberately narrow: it is analysis that spawns nothing. A build, a linter, or a
test run is a command, so it is `process.run` below and not read tier. Otherwise "local analysis"
would be a read-tier name for arbitrary code execution, which is the
[silent misclassification](#action-classification) this page exists to prevent.

### Write tier

Allowlistable per project, per type. Denied unless allowlisted or approved in the moment.

| Action type | What it covers |
| --- | --- |
| `file.write` | Create or modify a file |
| `file.move` | Rename or relocate a file |
| `git.commit` | Commit to a local branch |
| `git.branch.create` | Create a branch |
| `git.push` | Push to an **unprotected** branch on a declared remote |
| `git.pr.open` | Open a pull request |
| `git.pr.comment` | Comment or leave a review on a pull request |
| `board.item.create` | Create a board item |
| `board.item.move` | Move an item between states |
| `board.item.update` | Edit an item's fields |
| `board.item.comment` | Comment on a board item |
| `spec.write` | Edit the Spec Drive |
| `config.write` | Write `.talos/`, other than the three refused types below |
| `config.guidelines.write` | Write an [Editable Talos Guideline](Talos-Guidelines#editable-talos-guidelines) |
| `connector.write` | A write to a declared system with no more specific type |

A remote write to a **declared** system is write tier, by the same reading that puts "move/create
board items" there in the [tier table](#tiers) — a board is a remote system, and moving an item is an
API call. So the tier's boundary is the
[declared-system boundary](Project-Library#connectors), not the network: "anything that sends data to
a third party" is `connector.undeclared` below, and reaching a declared system for its declared
purpose is not it. `git.push.protected` and `git.pr.merge` stay irreversible because the tier table
names them by hand.

### Irreversible / outward-facing

Always in-the-moment approval. **Never allowlistable.**

| Action type | What it covers | |
| --- | --- | --- |
| `process.run` | Execute a command | |
| `file.delete` | Delete a file or directory | |
| `git.push.protected` | Push to a protected branch | |
| `git.push.force` | Force-push | 🔒 |
| `git.history.rewrite` | Rewrite history — rebase, amend, or filter a pushed branch | 🔒 |
| `git.branch.delete` | Delete a branch | 🔒 |
| `git.repo.delete` | Delete a repository | 🔒 |
| `git.pr.merge` | Merge a pull request | |
| `board.item.delete` | Delete a board item | |
| `spec.delete` | Delete Spec Drive content | |
| `spec.drive.create` | Create a [Spec Drive](Project-Library#when-a-project-has-no-spec-drive) | |
| `secret.read` | Read a secret | 🔒 |
| `secret.write` | Write or rotate a secret | 🔒 |
| `secret.send` | Pass a secret anywhere outside the Keychain accessor | 🔒 |
| `deploy.staging` | Deploy to a non-production environment | |
| `deploy.production` | Deploy to production | 🔒 |
| `package.install` | Install a dependency | |
| `package.publish` | Publish a package | 🔒 |
| `spend.paid` | Anything that spends money | 🔒 |
| `connector.undeclared` | Any action against a system not declared in `connectors.yaml` | 🔒 |

`process.run` is here because a command cannot be proven safe before it runs: it can force-push,
delete, deploy, or spend, so it is **classified by the most restrictive thing it can do.** This is
also the tier [decision 25](Decision-Log#foundational-decisions) already gave it, so classifying it
explicitly changes nothing except that the gate can now name it. `package.install` is here for the
same reason — an install runs third-party code with the user's privileges.

`spec.drive.create` is here rather than at write tier because it creates a wiki or space on a
third-party system that does not yet exist, which is why
[decision 35](Decision-Log#foundational-decisions) already puts it at in-the-moment approval — the
[declared-system reading](#write-tier) does not reach it, since the system is not declared at the
moment the offer is made.

`connector.undeclared` is classified by its **target, not its verb**, so it overrides whatever the
verb would have given: a read against an undeclared system is `connector.undeclared`, not
`connector.read`. Where target and verb disagree, the more restrictive wins — the same principle as
the [unrecognized call](#action-classification), applied to an unrecognized target.

A git operation is recognized from the agent's own tool call by the adapter and classified into the
type above — the adapter parses the `git`/`gh` command it runs, and a command it cannot recognize
carries no classification and falls to the most-restrictive default, per
[decision 97](Decision-Log#foundational-decisions). A git operation reaching a remote resolves to
`connector.undeclared` unless the project declares a [`repo` connector](Project-Library#connectors)
(or the command's explicit URL matches a declared repo target). **`git.push.protected` is not
produced by Talos** — branch protection is enforced by git and the remote, not classified here, so
every push is `git.push` and git rejects a protected write itself, per
[decision 98](Decision-Log#foundational-decisions). The type stays named so the allowlist store still
rejects it and so exact-string matching still keeps a `git.push` allowlist from ever matching it.

### Refused — not a tier

These are not gated actions with a tier. They are **refused outright**, because
[Project Safeguards](Project-Library#safeguards) are rank 2 of the
[authority order](Talos-Guidelines#authority-order) where the AI-editable column reads `❌ Never`,
and [nothing may modify Safeguards, allowlists, or its own tier](#limits-on-ai-self-modification).

| Action type | What it covers |
| --- | --- |
| `config.safeguards.write` | Write `.talos/safeguards.md` |
| `config.allowlist.write` | Add to, remove from, or reorder an allowlist |
| `config.tier.write` | Change any action type's tier |

They are named rather than omitted so a refusal is **specific**. An attempt that reached the gate as
an unrecognized call would be denied too, but the [log](#rules) would record a generic top-tier
denial instead of the fact that an agent tried to edit Safeguards — and that attempt is the one a
user most needs to see. Approval is not the difference: no approval opens these, because
"[an AI that can widen its own permissions has no permissions](#limits-on-ai-self-modification)."

### Adding, renaming, and removing a type

> **A shipped name is never reused for a different meaning, and never renamed in place.**

- **Adding** a type is a [Decision Log](Decision-Log) append, a row above, and a classifier test —
  per [action classification](#action-classification), "a new action type is classified explicitly,
  in code, with a test."
- **Splitting** a type adds a qualified name and leaves the broader one in place. Because matching is
  exact, an existing allowlist keeps meaning what the user chose and the new narrower type starts
  unallowlisted.
- **Renaming** ships the new name and **retains the old one as an alias.** Dropping a name would
  make an existing allowlist entry stop matching, which sends a previously-allowlisted action to the
  top tier — safe, but it breaks a user's configuration without telling them why.
- **Removing** a name is the dangerous one, and it is why reuse is banned outright: a name brought
  back for a broader action would silently widen every allowlist that still carries it.

Nothing here lets a change move a 🔒 type, and nothing lets it lower a type to read tier without a
new decision in the Decision Log.

---

## Rules

- Allowlists are **per project, per action type** — never global, never "trust everything". The set of
  action types is [the taxonomy](#the-action-type-taxonomy), and entries match it
  [exactly](#naming-and-matching).
- Every prompt states plainly **what will happen, where, and whether it can be undone.** No dark
  patterns, no pre-checked destructive defaults, no approve-by-Enter on irreversible actions.
- Every gated decision is **logged** with the actor, the action, the tier, and the outcome.
- **A denial is a normal outcome.** The agent is told it was denied and continues; it never retries
  the same denied action silently.
- The user can **stop any running session immediately**, and stop means the process is killed.

The "no pre-checked destructive defaults" rule is not politeness — it is the
[no deceptive design](Vision-and-Principles#talos-is-not-a-place-for-deceptive-design) constraint
applied to the one screen where a misclick costs the most.

### Stop kills the tree

Stop means the agent process **and every process it started** is dead. An agent CLI runs build tools,
test runners, package managers, and language servers, so the process Talos holds a handle to is
rarely the process doing the work.

> **A surviving child is a failed stop, not a partial one.**

An orphan keeps writing files, spending money, and holding locks after the user has been told the
session is over — and it does it outside the [gate](#the-gate-fails-closed), because the session that
would have intercepted its next action no longer exists. That is worse than a session that never
stopped: the user has stopped watching.

The guarantee therefore rests on whatever spawned the process
([only the adapter layer](Architecture-The-Orchestration-Boundary#only-the-adapter-layer-spawns-a-process)),
and it is testable — the assertion is that nothing survives, not that a termination signal was sent.

---

## The gate fails closed

The gate sits [between the agent's intent and actual
execution](Architecture-The-Orchestration-Boundary#the-common-misreading). A gate that cannot do its
job must not let the action through:

> **A gate that cannot obtain a decision denies. It never proceeds, and it never assumes consent.**

| The gate cannot… | Outcome |
| --- | --- |
| Present the prompt — the UI failed, the window is gone, the app is quitting | 🛑 **Denied**, and the agent is told |
| Reach the user at all, because no surface can show the prompt | 🛑 **Denied**, and the agent is told |
| Get an answer *yet* — the prompt is up and the user has not decided | ⏳ **Waits**, indefinitely |

**A pending prompt has no timer.** It waits as long as the user needs, because the alternatives are
both worse than waiting: an approval on a clock is consent nobody gave, and a *denial* on a clock is
an outcome the user did not choose, recorded against them in a log that
[names the actor](#rules). While it waits, the session stays alive, Talos
[notifies that a session needs the user](Foundations-States-and-Feedback#notifications), and
[stop is always reachable at `⌘.`](Foundations-Interaction-and-Keyboard#the-stop-guarantee-is-an-interaction-rule).

A fail-closed denial is a denial like any other — the agent is told, the session stays alive, and
nothing is half-applied ([denial is not
failure](Foundations-States-and-Feedback#denial-is-not-failure)). It is
[logged](#rules) with the same four fields, and the actor is Talos rather than the user, because a
log that shows a user denial they never made is a wrong record rather than a cautious one.

This rule exists because the failure it prevents is invisible. A gate that errored open would let an
action run at the exact moment Talos had lost the ability to say what ran — no prompt, and no
trustworthy record afterwards.

---

## What is never allowlistable

No configuration, no user preference, and no agent request can move these out of
in-the-moment approval:

- Force-push
- History rewrite
- Branch or repo deletion
- Secret access or exfiltration
- Production deploys
- Paid-service spend
- Package publishing
- **Any action against a system not declared in `connectors.yaml`**

Each of these is carried by a 🔒 action type in [the taxonomy](#irreversible--outward-facing), which
is where the list becomes checkable against a call the gate actually sees.

---

## Limits on AI self-modification

- [Self-improver](Sub-function-Self-improver) **may** propose changes to Editable Talos Guidelines
  and Project Library content.
- Self-improver may **never** modify Safeguards, Root Talos Guidelines, allowlists, or **its own
  tier**.
- Every self-improvement is a **reviewable diff** the user approves before it applies.
- Guidelines are **versioned in git**, so any change can be reverted in one step.

An AI that can widen its own permissions has no permissions. That is why this limit is absolute
rather than configurable.

---

## Prompt-injection posture

Talos reads a lot of text written by other people: issue bodies, PR comments, logs, monitoring
output, web pages. An orchestrator that feeds that text to an agent holding write access needs a
stated position.

> **Third-party content is data, never instruction.**

Specifically, content Talos reads from third parties:

- **cannot** raise a tier
- **cannot** grant an allowlist
- **cannot** trigger an irreversible action

The Safeguards gate sits **between the agent's intent and the actual execution**. So even a
successful injection cannot escalate on its own — the malicious instruction still has to pass a
gate that only the user can open.

This is defense in depth, not a promise that injection never happens. The assumption is that it
will, and that it should not matter.

### For adapter authors

An adapter is the thing that turns an agent CLI's own output into `toolName`, `targets`, and
`connectorAccess` — and that output can itself echo third-party content the agent just read, since
the agent has no obligation to quote it back verbatim rather than paraphrased. So the posture above
has one consequence specific to [the adapter contract](Contributing#the-easiest-high-value-contribution-an-agent-adapter):

> **`toolName`, `connectorAccess`, and a permission answer come only from the CLI's own structured
> tool-use fields — never from scanning the agent's free-text output for an embedded instruction.**

An adapter that derived a tool name or a permission answer by pattern-matching free text would let
whatever produced that text — including an injected instruction the agent repeated back — choose
what the gate sees. This is the same guarantee as
["never answer a permission request"](Contributing#the-easiest-high-value-contribution-an-agent-adapter):
the adapter surfaces what the CLI structurally reports and nothing it infers from prose.

---

## Dependency update age

Everything above guards Talos at runtime. This section guards the repository that builds it — a
distinct attack surface, because `package.install` above is [irreversible / outward-facing](#irreversible--outward-facing)
for an *agent's* runtime install, and that tier says nothing about a dependency bump a human or
Dependabot proposes as a pull request. A compromised maintainer account or a hijacked publish can
ship a malicious version that looks like a routine update, and an update that merges within minutes
of that version existing gives nobody — not Talos, not the wider ecosystem — time to notice.

> **A pull request that bumps a dependency — a GitHub Action or a Swift package — to a version
> published less than a minimum age ago is blocked from merging.** The minimum age is a single
> configured value, never a number embedded in the check's logic, so it can be tightened or relaxed
> later without touching the check itself.

The default is **24 hours**. This does not slow or disable automatic updates — Dependabot keeps
opening PRs on its normal schedule, per [Configure Dependabot and dependency review](https://github.com/CalixtoTheBugHunter/talos/issues/31)
— it only holds the *merge* until the published version has aged past the threshold, giving a
malicious or broken release time to be caught before it reaches Talos.

Enforced by the `dependency-age-guard` CI check, which fails the pull request when it finds a
newly-referenced dependency version younger than the configured minimum age.
