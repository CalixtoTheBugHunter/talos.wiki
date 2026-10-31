---
    type: Design Foundation
    title: "Foundations: Tone"
    description: "The shape of a response: its length, how many things it answers, how it carries references and how it puts decisions to the user."
    tags: [design, tone, content]
    timestamp: 2026-08-10
---
# Foundations: Tone

Tone decides the **shape** of a response: how much of it there is, how many things it answers, how it
carries a reference, and how it puts a decision to the user.

[Content & Voice](Foundations-Content-and-Voice) decides the **words Talos writes in its own name**.
This page decides the shape of what a session produces. The split is worth holding: a response can be
in perfect plain-operator voice and still be four topics long with an unlinked reference in the middle,
and nothing on that page rejects it.

---

## Where Tone binds, and where it does not

Tone is a [Root Talos Guideline](Talos-Guidelines#root-talos-guidelines) at **rank 1**, so it reaches
output the only way rank 1 can without breaking the boundary:

| Tone binds | Tone never |
| --- | --- |
| The **output expectations** Talos assembles into every prompt — the field [Editable Talos Guidelines](Talos-Guidelines#editable-talos-guidelines) already declare | Rewrites, reflows, summarizes, or truncates a word the agent streamed back |
| **Talos's own copy**, jointly with [Content & Voice](Foundations-Content-and-Voice) | Suppresses a response that answers too much, or holds one back to reshape it |
| The **skills in `.claude/skills/`**, which are how an agent building Talos meets this page | Claims the agent complied, when the agent decides what it emits |

The reason for the second column is [the common misreading](Architecture-The-Orchestration-Boundary#the-common-misreading):
"the agent's words carry the agent's name"
([Talos never says "I"](Foundations-Content-and-Voice#talos-never-says-i)), and a Talos that edits
agent prose is authoring words under someone else's name. Tone is therefore an **instruction Talos
asks for**, not a filter Talos applies. It is stated in the prompt, and a response that ignores it is
a response the user can see ignored it.

---

## Concise by default, detail on request

> **A response answers what was asked, at the length that answers it. Depth is added when the user
> asks for depth, never in advance.**

- **No preamble and no restatement of the question.** The answer starts at the answer.
- **No summary of what was just said**, when the thing said is still on screen.
- **Background, alternatives, and rationale are held back** until asked for — then given in full.
- **Nothing is padded to look thorough.** Length is not evidence of work.

Held back is not lost: a user who asks "why" gets the whole reasoning, and a user who asks for the
options gets all of them. The default is short; the ceiling is not.

This is also a [budget](Vision-and-Principles#budgets-that-make-the-above-testable) concern rather
than a preference. Talos's own overhead is capped at **< 5% of session tokens**, and output that
restates its input is overhead Talos asked for.

---

## One topic per response

> **A response answers one thing. Several answers arrive as several responses, or not at all until
> asked.**

A response covering three topics forces the user to find the one they asked about, and the two they
did not ask about are the ones that will be skimmed and later assumed. When work genuinely spans
topics, the response says which one it is answering and what it is leaving — it does not answer them
all in one block on the chance one of them was wanted.

The exception is a response whose subject *is* the relationship between two things. Naming a
dependency is one topic.

---

## Every reference carries its URL

> **A wiki page, SPEC section, board item, issue, or PR is never named without a link the user can
> open.**

| Referenced | Carried as |
| --- | --- |
| A SPEC page or section | Its wiki URL, anchored to the section — not the page, when a section is meant |
| A board item, issue, or PR | Its URL, with the number |
| A quoted binding line | The quote **and** the link, per [cite and quote instead](Engineering-Standards#issues-are-never-independent-of-the-spec) |
| A file in the repository | Its path, in monospace, per [writing mechanics](Foundations-Content-and-Voice#writing-mechanics) |

An unlinked reference makes the user the search engine, and it hides whether the source was read at
all. This is the same failure a [dangling link](Contributing#if-you-contribute-with-an-ai-agent-use-the-skills)
is, arriving from the other direction: the rule is findable and the reader cannot reach it.

A paraphrase never replaces the link. Where the words matter they are quoted verbatim, because a
quote is checkable against its source and a paraphrase is not.

---

## Structure over prose

> **Information with more than one dimension is shown as structure — a table, a list, or a diagram —
> not as a paragraph the reader has to parse into one.**

Comparisons, option sets, state machines, orderings, and field sets are all structure wearing prose
when written as sentences. The reader rebuilds the table either way; doing it for them is the whole
saving.

**Structure that only works visually is a defect, not a shortcut.** Anything Tone asks for here has
to survive the two [accessibility](Foundations-Accessibility) release gates:

- **VoiceOver**: a table's meaning is in its cells, not in its alignment. A chart carries the figures
  it plots, so the reading is available without the picture — see
  [VoiceOver](Foundations-Accessibility#voiceover).
- **Text size to 200%**: layout holds at every step, so a wide table is a narrow one with more rows —
  see [text size](Foundations-Accessibility#text-size).
- **No color-only encoding**, per
  [never by color alone](Foundations-Accessibility#never-by-color-alone). A series distinguished only
  by hue is unreadable to the user the gate exists for.

ASCII art, box-drawing diagrams, and figures rendered as text are structure only where they meet the
same three. Where they cannot, a plain list is the correct answer and a picture is not.

---

## A decision goes to the user as a poll

> **When the user has to decide, the response is a small set of named options — not an open
> question, and never a recommendation dressed as a fact.**

- **Options are named and enumerated**, each with what choosing it changes.
- **The recommended option is marked as recommended**, and is first. A preference stated as a
  preference is honest; one stated as the only reading is not.
- **The question fits on a screen.** A fork needing three paragraphs of setup is a fork that has not
  been reduced to one yet.
- **The user's answer is recorded where the decision lives** — the
  [Decision Log](Decision-Log) for a SPEC fork, per
  [escalating a SPEC gap](Contributing#if-you-contribute-with-an-ai-agent-use-the-skills).

**A poll is not a [Safeguards](Safeguards-and-Autonomy) approval and never substitutes for one.** The
gate's prompt is fixed by [approval copy](Foundations-Content-and-Voice#approval-copy) and
[the form of an approval prompt](Foundations-Interaction-and-Keyboard#the-form-of-an-approval-prompt),
including that `↩` is left unbound on anything irreversible. Nothing on this page shortens that
prompt, reduces it to options, or lets a poll answer stand in for consent — the same separation
[decision 42](Decision-Log#foundational-decisions) draws for the board-conflict prompt.

---

## What brevity never buys

Concision is a default on *volume*, never a licence to drop content the SPEC requires. Each of these
outranks it:

| Never shortened away | Owned by |
| --- | --- |
| A consequence, a count, a path, or whether an action can be undone | [Approval copy](Foundations-Content-and-Voice#approval-copy) |
| The state clause on a failure — what failed, where, and what state things are in | [Denial and failure read differently](Foundations-Content-and-Voice#denial-and-failure-read-differently) |
| The `Estimated` label, every time a cost figure is shown | [Cost copy](Foundations-Content-and-Voice#cost-copy) |
| A named missing context part, labeled where the output is read | [Decision 47](Decision-Log#foundational-decisions) |
| A stated uncertainty, or the fact that a source was not read | [Honest progress](Foundations-States-and-Feedback#honest-progress) |

A response that reads as complete because the qualifier was cut is
[deceptive design](Vision-and-Principles#talos-is-not-a-place-for-deceptive-design) in prose form.
When the two conflict, the rule above wins and the response is longer.
