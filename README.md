# Tide — reproductive health trends

A local-only research prototype for recording consented reproductive-health inputs and reviewing reported changes over time. It uses fictional demo records by default, does not calculate a fertility score, and does not diagnose, predict pregnancy, or prescribe treatment. It is not a medical device.

## Run the local Python app

Requirements: Python 3.11 or later. The dashboard and local storage run without an Azure account or hosted service.

```sh
cd fertility-agent
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[test]"
streamlit run app.py
```

On Windows PowerShell, activate the environment with `.venv\Scripts\Activate.ps1` instead. The app opens in a browser. It seeds five clearly fictional examples into the local database on first run; it does not seed real-person records.

### Optional local guideline Q&A

Install and start [Ollama](https://ollama.com/), then download the default model:

```sh
ollama pull qwen3:4b
```

Open the app's “Ask about the selected history” panel and submit an educational question. Guideline passages are retrieved from the local ChromaDB store and supplied to the local model. The response is limited to cited discussion topics and is blocked when evidence or safety checks fail. Model use is optional; the dashboard, records, and trend summaries work without it. The app only accepts a model host on localhost; do not expose this prototype to real patient data.

To run the safety and privacy tests:

```sh
pytest
```

Run the command from `fertility-agent` after installing the test extra.

## Local data and privacy limits

- The SQLite database and ChromaDB index are stored under `fertility-agent/.data/` by default. Set `FERTILITY_DATA_DIR` to use another local directory.
- Health observations are encrypted at rest with a local Fernet key. The key is created at `.data/local.key` with owner-only file permissions. `FERTILITY_ENCRYPTION_KEY` can supply a Fernet key instead; keep it private and back it up securely. Losing the key makes saved observations unreadable.
- Consent is recorded by category. Revoking a category erases that category from saved observations. Employment and insurance uses are rejected and logged.
- Names, consent state, timestamps, and audit metadata are SQLite metadata and are not encrypted by this prototype. Use synthetic or non-identifying names; do not enter identifying information or real patient records.
- Cohort summaries include synthetic examples only and suppress groups smaller than five. They are illustrative, not population-health estimates.
- The hosted website preview contains synthetic examples only. The local Python app and website preview do not share data.

## Components and Microsoft Foundry portability

The current implementation is intentionally local and does not call Microsoft Foundry, Azure AI Search, or Azure-hosted models. The table describes possible migration counterparts, not existing integrations.

| Current local component | Role today | Possible Foundry migration |
| --- | --- | --- |
| `fertility_agent/workflow.py` with LangGraph | Retrieves guideline evidence, invokes a local Ollama model, validates citations and allowed options, and fails closed on safety checks. | Rebuild the bounded flow as a Foundry Agent workflow; preserve evidence requirements, output validation, and human review. |
| `fertility_agent/rag.py` with ChromaDB | Stores guideline passages locally and retrieves a small set using deterministic local feature-hash embeddings. | Move approved, versioned guideline content to Azure AI Search with a reviewed vectorization and citation strategy. |
| Ollama (`qwen3:4b` by default) | Optional local language model; no model call is needed for core dashboard use. | Select and evaluate a suitable Foundry model deployment; do not assume behavior or safety transfers unchanged. |
| `fertility_agent/workflow.py` and `tests/test_safety.py` | Deterministic output gates and regression checks for citations, allowed options, alarmist language, bias, and private-value repetition. | Extend with Foundry Responsible AI evaluations, content safeguards, red-team tests, monitoring, and clinician review. Existing tests are not clinical validation. |
| `fertility_agent/storage.py` and `security.py` | SQLite, encrypted observation payloads, local key management, category-level consent, revocation, audit events, and prohibited-purpose blocks. | Design a separately reviewed Azure storage and identity model with least privilege, encryption/key management, audit retention, deletion behavior, and explicit consent. |
| No MCP server is included | The prototype has no external data connector or tool server. | Add narrowly scoped MCP tools only when there is a justified, consented workflow; validate tool identity, authorization, data minimization, and audit behavior. |

## Clinical and responsible-use limits

Guideline summaries and links are educational, may become outdated, and must be checked against their current official publications. AMH, FSH, and other reported values are shown as recorded; trends are descriptive and are not a personal assessment of reproductive potential. Missing information and uncertainty limit interpretation. A qualified clinician must evaluate results in context. Never use reproductive data for hiring, employment, insurance eligibility, or premiums.
