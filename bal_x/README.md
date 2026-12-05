# EduShield

An AI agent that helps students check study-abroad claims — universities, consultancies, fee/scholarship promises, websites, and offer letters — against independent official sources. It presents evidence and risk indicators, but never delivers a verdict; the student stays the final decision-maker.

## How it works

A multi-agent pipeline:

1. **Intent gate** — decides whether/what to investigate.
2. **Sanitiser** — strips HTML and redacts PII (emails, phones, cards, IDs).
3. **Planner** — builds a retrieval plan.
4. **Extractor** — breaks the input into verifiable claims.
5. **Evidence retrieval + Domain cross-check** — checks official registers and the domain's registration date (RDAP).
6. **Risk reasoner** — explains risk with cited evidence.
7. **Citation / Grounding gates** — drop uncited claims and block verdict wording.
8. **Action planner** — gives the student a manual checklist.
9. **Human-in-the-loop** — the student can accept, dismiss, or request further investigation.

Key rule: a website existing does not prove legitimacy — claims are checked against official registries, not just the institution's own site.

## Technologies used

- **Python 3.11+**
- **FastAPI** + **Uvicorn** — web server and REST API
- **Pydantic** — request/response validation
- **httpx** — live website fetch and RDAP lookups
- **Ollama** — local, free LLMs (`mistral`, fallback `llama2`); no API keys
- **RDAP (rdap.org)** — domain registration date
- Bundled snapshot of official registries (e.g. UGC, UK OfS, Companies House) in `data.py`
- **HTML/CSS/JavaScript** static frontend (`edushield/static/index.html`)
- **pytest** — test suite

## Run

```bash
cd backend
pip install -r requirements.txt
ollama serve            # if not already running
uvicorn edushield.app:app --reload
```

Open http://127.0.0.1:8000
