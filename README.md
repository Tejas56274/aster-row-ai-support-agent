# Aster & Row — Reliable RAG Support Agent

**Take‑home implementation for the AI Agent Intern assignment**

## Overview

A small, reliability‑first customer support agent built on the supplied Aster & Row knowledge base and mock order data. It demonstrates:

- Metadata‑aware retrieval over `knowledge-base/*.md`
- Active/official policy precedence with supersession handling
- Source citations (filename + heading)
- Safe abstention when evidence is insufficient
- Explicit handling of genuine active‑source conflicts
- An order‑lookup tool that returns only customer‑safe fields
- Order‑ID normalization and graceful handling of missing/unknown IDs
- Multi‑turn session context for follow‑up questions
- Prompt‑injection resistance for retrieved content
- Privacy protection for internal order fields
- Structured debug traces
- Deterministic regression/evaluation tests
- A minimal Streamlit UI

## Design Choices

- **Framework:** Python 3.10+ + Streamlit
- **Retrieval:** Transparent local TF‑IDF‑style lexical retriever (`app/rag.py`). The corpus is tiny, so a deterministic in‑memory index avoids external dependencies and makes precedence/evaluation easy to inspect.
- **Generation / Agent Behavior:** Core response policy is deterministic and grounded in retrieved company content. This keeps high‑risk behaviours (policy precedence, tool calls, privacy, abstention, handoff) testable without relying on nondeterministic LLM outputs. The generation layer can be swapped for an LLM while preserving these contracts.
- **Storage:** In‑memory index and supplied JSON order file; no production vector database required.

## Setup

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

> **Note:** No API key is required.

## Running the CLI

```bash
python -m app.main            # normal mode
python -m app.main --debug    # enable structured debug logs
```

## Running the Web UI

```bash
streamlit run app/streamlit_app.py
```

The UI displays the answer and an expandable debug panel that shows retrieved passages, tool calls, sanitized tool results, and handoff state.

## Evaluation Suite

```bash
python evaluation/run_evaluation.py
```

The suite covers all 15 visible cases plus 7 original regression cases. It prints per‑case results, category aggregates, and an overall score.

## Tests

```bash
pytest -q
```

All tests pass:

```
22/22 cases passed (100.0%)
pytest: 12 passed
```

## Why This Change?

The updated README adds a clearer structure, consistent formatting, and concise bullet points, making it easier for new contributors to understand the project’s purpose, setup, and usage without altering any code behavior.