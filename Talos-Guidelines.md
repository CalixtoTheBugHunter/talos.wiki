# Talos Guidelines

Talos has two kinds of guidelines. **This split is what makes Talos worthy of trust.**

One kind makes the app work and only Talos developers can touch it. The other shapes how Talos
behaves on your project, and both you and Talos can edit it. Keeping them apart is what allows
[Self-improver](Sub-function-Self-improver) to exist without being dangerous.

---

## Root Talos Guidelines

These make the Talos app actually work. Editable **only by Talos developers** and shipped via
releases.

**Examples:** translation system, UI, unit and E2E tests, releases, security improvements,
customer service tools.

Root guidelines are **compiled into the app**. They are not on disk for a user or an AI to edit.

---

## Editable Talos Guidelines

These are editable by [Self-improver](Sub-function-Self-improver) **and by users**. They affect how
the sub-functions behave for a specific project, and they have a **lower level of access than Root
Talos Guidelines**.

They live in `.talos/guidelines/` (see [Project Library](Project-Library#where-it-lives)), one file
per sub-function, in Markdown:

| File | Drives | Status |
| --- | --- | --- |
| `assistant.md` | [Assistant](Sub-function-Assistant) | Active at MVP |
| `automator.md` | [Automator](Sub-function-Automator) | Active at MVP |
| `advisor.md` | [Advisor](Sub-function-Advisor) | Present but inert |
| `self-improver.md` | [Self-improver](Sub-function-Self-improver) | Present but inert |

Each file declares:

- its **purpose**
- the **context** it wants assembled
- its **token ceiling**
- its **output expectations**

Because they are versioned in the repo, **every Self-improver change is a reviewable diff.**

The token ceiling is not decoration — it is how the
[< 5% token overhead budget](Vision-and-Principles#budgets-that-make-the-above-testable) is
enforced per sub-function rather than measured after the fact.

---

## Authority order

When two sources conflict, the **higher one wins**:

| Rank | Source | AI-editable? |
| --- | --- | --- |
| 1 | [Root Talos Guidelines](#root-talos-guidelines) | ❌ Never |
| 2 | [Project Safeguards](Project-Library#safeguards) | ❌ Never |
| 3 | [Spec Drive](Project-Library#spec-drive) | ✅ When the user decides |
| 4 | [Editable Talos Guidelines](#editable-talos-guidelines) | ✅ With approval |
| 5 | Session-level user instruction | — |

A user can override **#4** in the moment.

**Nothing at runtime overrides #1 or #2.** Not the user in a session, not an agent, not
Self-improver, and not content Talos reads from a third party — see
[prompt-injection posture](Safeguards-and-Autonomy#prompt-injection-posture).
