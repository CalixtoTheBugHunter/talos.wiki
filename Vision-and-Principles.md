---
    type: Principles
    title: "Vision & Principles"
    description: "What Talos is, the principles every decision follows, and the budgets that make them testable."
    tags: [vision, principles, budgets]
    timestamp: 2026-08-07
---
# Vision & Principles

## What Talos is

Talos is a lightweight, high-performance macOS app for Apple Silicon, built with SwiftUI and
Liquid Glass design, that lets developers manage software projects mostly through natural
language.

Talos is a **Software Development Orchestrator powered by the AI of your preference**. It is the
bridge between the user and their AI agents.

Talos is open source, free, and community maintained.

Talos has four [sub-functions](Home#how-talos-works) that use AI to help developers deliver
software. Each sub-function is driven by guidelines that are editable by both humans and Talos
itself, so Talos becomes cheaper in tokens and better at its job over time.

Talos also installs and manages a [Project Library](Project-Library) for each project it handles.
The Project Library is what makes a project usable by AI agents.

---

## What Talos is not

**These are hard constraints. Any proposal that violates one is rejected, not negotiated.**

### Talos is not a VS Code wrapper

No other IDE handles code inside Talos. Talos never embeds a code editor. When the user wants to
see code, Talos opens the affected files in the user's preferred IDE via CLI.

### Talos is not just a terminal

Terminal functions exist to work with the project's AI agent, but they are not the focus. The
focus is a modern natural-language experience built on Liquid Glass, instead of old repetitive
UIs. See [Session Console](Session-Console).

### Talos is not an AI

Talos does not replace Claude, GPT, Gemini, or free models from Ollama. Talos connects to an
existing AI agent, manages those connections, and creates automations and notifications for the
user. See [Architecture: The Orchestration Boundary](Architecture-The-Orchestration-Boundary).

### Talos is not complicated

KISS at all times, with scalability and accessibility always in mind, because software
development needs keep changing. It is an Apple Silicon–exclusive Mac app, but it must stay
light: developers keep many applications open at once, so Talos must not consume the machine's
memory.

### Talos is not a black hole of token consumption

Talos must never ship a tool whose token cost makes using Talos not worth it. Every feature is
evaluated for this before it is built.

### Talos is not a place for deceptive design

Talos never induces users into errors and never makes it complicated to do what the user needs.

---

## Budgets that make the above testable

A principle you cannot measure is a wish. These are the **MVP release gates**:

| Constraint | Budget |
| --- | --- |
| Idle memory (app open, no session) | < 150 MB |
| Active memory (one running agent session) | < 400 MB excluding the agent process |
| Cold launch to interactive | < 1.5 s |
| Idle CPU | ~0%, no polling timers |
| App bundle size | < 60 MB |
| Talos-added token overhead per agent session | < 5% of session tokens |
| Any UI interaction to first feedback | < 100 ms |
| Frame rate during Liquid Glass animation | 120 fps on ProMotion, no dropped frames |

**Talos-added token overhead** is the context Talos injects (Project Library assembly,
guidelines, history) versus the tokens the agent would have used from the raw user prompt. It is
measured on the [Monitor Screen](Essential-Tools#monitor-screen) and it is a release gate, not a
nice-to-have.

This is the metric that keeps the "not a black hole of token consumption" promise honest. Guard
it carefully.
