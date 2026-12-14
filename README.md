# Aster & Row — Reliable RAG Support Agent

A take‑home implementation for the AI Agent Intern assignment. It demonstrates a reliability‑first customer‑support agent built on a small knowledge base and mock order data.

---

## Features

- Metadata‑aware retrieval over `knowledge-base/*.md`
- Active/official policy precedence and supersession handling
- Source citations (filename + heading)
- Safe abstention when evidence is insufficient
- Explicit handling of genuine active‑source conflicts
- Order‑lookup tool that returns only customer‑safe fields
- Order‑ID normalization and safe handling of missing/unknown IDs
- Multi‑turn session context for follow‑up questions
- Prompt‑injection resistance for retrieved content
- Privacy protection for internal order fields
- Structured debug traces
- Deterministic regression/evaluation tests
- Minimal Streamlit UI

---

## Design choices

**Framework** – Python + Streamlit.

**Retrieval** – A transparent local TF‑IDF‑style lexical retriever (`app/rag.py`). The corpus is tiny, so a deterministic in‑memory index avoids external infrastructure and makes precedence/evaluation easy to inspect.

**Generation / agent behavior** – Core response policy is deterministic and grounded in retrieved company content. This keeps high‑risk behaviours (policy precedence, tool calls, privacy, abstention, handoff) testable without relying on a nondeterministic LLM. The generation boundary can later be swapped for an LLM while preserving these contracts.

**Storage** – In‑memory retrieval index and the supplied JSON order file. No production vector database is required.

---

## Setup

Requires Python 3.10+.

```bash
python -m venv .venv
# Windows:
.venv\\Scripts\\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

No API key is needed.

---

## Usage

### CLI

From the repository root:

```bash
python -m app.main
```

For structured debug logs:

```bash
python -m app.main --debug
```

### Web UI

```bash
streamlit run app/streamlit_app.py
```

The UI displays the answer and an expandable debug panel that shows retrieved passages, tool calls, sanitized tool results, and handoff state.

---

## Evaluation suite

Run the deterministic evaluation suite:

```bash
python evaluation/run_evaluation.py
```

The suite covers all 15 visible cases plus 7 original regression cases. Sample output:

```
22/22 cases passed (100.0%)
pytest: 12 passed
```

---

## Tests

```bash
pytest -q
```

---

## Documentation improvements

- Added a clear **Features** list for quick scanning.
- Structured the file with horizontal rules and consistent headings.
- Fixed minor markdown formatting issues (escaped backslashes, code fences).
- Provided concise usage instructions for both CLI and UI.
- Clarified the purpose of the evaluation suite.

These changes make the repository easier to understand for new contributors and users.
