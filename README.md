# llm-context-compression-fs
Filesystem-based context compression for LLMs. Keeps full source data immutable while generating model-aware, resizeable, human-readable compressed views that fit different context windows.
# Filesystem-based Context Compression for Local AI Systems

This repository documents and implements a **filesystem-level context compression architecture** for local and sovereign AI systems.

The core idea is to **keep full, immutable source material** while generating **model-aware, resizeable, and human-readable compressed views** that fit into varying LLM context windows.

The system is designed to be:

* reversible
* model-agnostic
* auditable
* human-readable
* future-proof

---

## Motivation

Large Language Models do not suffer from *memory limits*, but from **context window limits**.

Naively feeding raw history, conversations, or documents into a model quickly leads to:

* token overflow
* loss of structure
* confusion due to conflicting information
* brittle prompting

Fine-tuning personal or evolving context into model weights introduces long-term risks:

* irreversible memory drift
* loss of explainability
* coupling to a specific model

This project treats **context compression as a first-class, explicit system layer** — not as an implicit side effect of prompting or training.

---

## Core Principles

1. **Source is immutable**

   * Raw work, conversations, and outputs are never modified.
2. **Compression is derived**

   * Summaries are views, not truth.
3. **Compression is model-profile-specific**

   * Different models require different context densities.
4. **Everything is human-readable**

   * Markdown and minimal JSON only.
5. **Everything is redoable**

   * Deleting compressed artifacts must never lose information.

---

## High-Level Architecture

```
SOURCE (immutable truth)
   ↓
COMPRESSION (redoable views)
   ↓
CONTEXT (runtime assembly)
```

---

## Filesystem Layout

```text
/ai/
├── source/                     # immutable, full-fidelity truth
│   ├── conversations/
│   ├── work/
│   ├── outputs/
│   └── decisions/
│
├── compression/                # derived, redoable artifacts
│   ├── profiles/               # compression configurations
│   ├── summaries/              # compressed markdown views
│   └── indexes/                # provenance & traceability
│
├── context/                    # runtime-assembled model context
│   ├── active/
│   └── assembled/
│
├── agents/                     # compression & critique agents
├── prompts/                    # summarization & sizing prompts
└── runs/                       # execution logs
```

---

## Source Layer (`/source`)

Contains **full, uncompressed material**, e.g.:

* raw conversations
* work notes
* research outputs
* decisions and logs

Characteristics:

* may be large
* may be contradictory
* may be emotional or verbose
* never modified by agents

This is the **single source of truth**.

---

## Compression Profiles (`/compression/profiles`)

Compression profiles define **how aggressively context should be reduced** for a given model or deployment.

Example:

```md
# profile: llama70b_32k

max_context_tokens: 28000
target_summary_tokens: 3000

rules:
  goals:
    max_bullets: 5
  priorities:
    max_bullets: 7
  patterns:
    max_bullets: 5
  decisions:
    keep_last: 10
  conversations:
    compress_ratio: 15:1
```

Profiles make the system:

* model-aware
* resizeable
* reproducible

Switching models only requires re-running compression with a different profile.

---

## Compression Artifacts (`/compression/summaries`)

Generated summaries are stored per profile:

```text
/compression/summaries/
├── llama70b_32k/
│   ├── goals.md
│   ├── priorities.md
│   ├── patterns.md
│   ├── conversations.md
│   └── decisions.md
```

Properties:

* concise
* structured
* readable by humans and models
* safe to delete and regenerate

---

## Indexes & Traceability (`/compression/indexes`)

Every compressed artifact maintains **explicit provenance**:

```json
{
  "goals.md": [
    "source/work/2024-goals.md",
    "source/conversations/2025-01-05.md"
  ]
}
```

This enables:

* auditability
* re-expansion
* debugging of model behavior
* trust in summaries

---

## Context Assembly (`/context/assembled`)

Runtime context is **assembled, never handwritten**.

Example:

```md
# System Context (profile: llama70b_32k)

## Goals
{{compression/summaries/llama70b_32k/goals.md}}

## Priorities
{{compression/summaries/llama70b_32k/priorities.md}}

## Patterns
{{compression/summaries/llama70b_32k/patterns.md}}

## Recent Conversation
{{last_n_messages}}
```

Only what fits the current model’s context window is loaded.

---

## Agents

Minimal, stateless agents are used:

* **Summarizer** – generates compressed views
* **Critic** – checks for loss of intent or contradictions
* **Sizer** – enforces token budgets per profile

Agents never modify source data.

---

## Why This Design

Compared to alternatives:

| Approach           | Reversible | Model-aware | Human-readable | Auditable |
| ------------------ | ---------- | ----------- | -------------- | --------- |
| Fine-tuning memory | ❌          | ❌           | ❌              | ❌         |
| Vector DB only     | ❌          | ⚠️          | ❌              | ❌         |
| Raw chat history   | ❌          | ❌           | ⚠️             | ⚠️        |
| **This system**    | ✅          | ✅           | ✅              | ✅         |

---

## Intended Use Cases

* Long-running AI sparring partners
* Sovereign / on-prem AI deployments
* PreSales AI infrastructure evaluations
* Research systems with evolving context
* Model switching without memory loss

---

## Status

This repository currently documents:

* architecture
* filesystem design
* invariants and constraints

Next steps:

* reference compression prompts
* token budgeting logic
* CLI or n8n integration
* example compression runs

---

## License / Usage

Open for experimentation and iteration.
No dependency on specific vendors, models, or cloud providers.
