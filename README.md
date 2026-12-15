# Aster & Row — Reliable RAG Support Agent

Take‑home implementation for the AI Agent Intern assignment.

## Overview

A small, reliability‑first customer support agent built over the supplied Aster & Row knowledge base and mock order data. It demonstrates:

- metadata‑aware retrieval over `knowledge-base/*.md`
- active/official policy precedence and supersession handling
- source citations (filename + heading)
- safe abstention when evidence is insufficient
- explicit handling of genuine active‑source conflicts
- an order‑lookup tool that returns only customer‑safe fields
- order‑ID normalization and safe handling of missing/unknown IDs
- multi‑turn session context for follow‑up questions
- prompt‑injection resistance for retrieved content
- privacy protection for internal order fields
- structured debug traces
- deterministic regression/evaluation tests
- a minimal Streamlit interface

## Design choices

**Framework:** Python 3.10+ with Streamlit.

**Retrieval:** Transparent local TF‑IDF‑style lexical retriever (`app/rag.py`).

**Generation/agent behavior:** Deterministic, policy‑driven core that can be replaced by an LLM while preserving contracts.

**Storage:** In‑memory index and supplied JSON order file; no external vector DB.

## Setup

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

No API key is required.

## Running the CLI

```bash
python -m app.main          # normal mode
python -m app.main --debug  # with structured debug logs
```

## Running the web UI

```bash
streamlit run app/streamlit_app.py
```

The UI shows the answer and an expander with retrieved passages, tool calls, sanitized tool results, and handoff state.

## Evaluation suite

```bash
python evaluation/run_evaluation.py
```

The suite covers all 15 visible cases plus 7 original regression cases and prints per‑case results, category aggregates, and the overall score.

## Tests

```bash
pytest -q
```

All tests pass:

```
22/22 cases passed (100.0%)
pytest: 12 passed
```

## License

[MIT License](LICENSE)
