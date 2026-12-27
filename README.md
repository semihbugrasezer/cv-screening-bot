# CV Screening Bot

[![CI](https://github.com/semihbugrasezer/cv-screening-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/semihbugrasezer/cv-screening-bot/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.13%20%7C%203.14-blue)

A Telegram bot that screens CVs against criteria written in plain language, using a local LLM. Every non-trivial score must point to a quote that really exists in the CV; averages and rankings are computed in code, not by the model.

**English** · [Türkçe](README.tr.md)

> Built as a technical assignment and kept as a demo. The bot's replies and the detailed documents in `docs/` are in Turkish.

## What it does

- **Criteria in free text:** "Evaluate for React experience, clean code and remote work" becomes a structured list. No fixed form, no command needed.
- **One CV:** a Markdown report with scores, strengths, weaknesses and recommendations.
- **Two to five CVs:** a Top-3 ranking as schema-validated JSON.
- **Everyday chat:** conversation history in SQLite with a rolling summary.
- **Bad files stop early:** corrupted, encrypted, empty and image-only PDFs are rejected before any model call.

## How a score is made

```mermaid
flowchart LR
    PDF[PDF] --> T[Text<br/>PyMuPDF]
    C[Criteria in<br/>free text] --> X
    T --> X[LLM: extract profile<br/>and quote drafts]
    X --> G[Code: keep only quotes<br/>found in the source]
    G --> V[LLM: does the quote support<br/>the criterion?]
    V --> E[LLM: score, citing<br/>evidence IDs only]
    E --> S[Code: check IDs,<br/>average, rank]
    S --> R[Report or Top-3 JSON]
```

The model is treated as an unreliable dependency:

- **Quotes are checked in code.** A quote is accepted only if it matches the source text, ignoring line-break whitespace. The code, not the model, assigns evidence IDs.
- **Unsupported scores become 0.** A score of 20 or more needs at least one verified supporting quote for the same criterion.
- **The scoring step never sees the raw CV,** only the validated JSON. This limits what instructions hidden in a CV can influence.
- **Output is schema-constrained** with Pydantic, with one repair attempt and then a controlled error.

## Results

Recorded runs with five synthetic CVs, each passing the acceptance script:

| Model | Runtime | Five-CV batch |
| --- | --- | --- |
| `qwen2.5:7b` | Ollama, Apple M2, 16 GB | 991 s |
| `google/gemma-4-e4b` | LM Studio, Apple M2, 16 GB | 1,564 s |
| Same acceptance test after the evidence verifier was added | Remote GPU | 180 s |

These runs check structure, evidence and ranking on a small synthetic set. They are not a measure of hiring accuracy. Full log, including failures and fixes: [docs/VALIDATION.md](docs/VALIDATION.md) (Turkish).

<p>
  <img src="docs/images/demo-batch-json-1.png" alt="Five CVs sent to the bot and the start of the Top-3 JSON reply" width="380">
  <img src="docs/images/demo-batch-json-2.png" alt="The rest of the Top-3 JSON reply" width="380">
</p>

## Run locally

Requires Python 3.13 or 3.14, a Telegram bot token from BotFather and a local model server.

```bash
git clone https://github.com/semihbugrasezer/cv-screening-bot.git
cd cv-screening-bot
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # set TELEGRAM_BOT_TOKEN
ollama pull qwen2.5:7b
python main.py
```

LM Studio and vLLM work through the same OpenAI-compatible adapter; see [.env.example](.env.example). vLLM has not been tested live.

Commands: `/criteria`, `/criteria_show`, `/batch`, `/analyze`, `/cancel`, `/reset`.

## Code layout

```text
app/domain/          Schemas, errors, LLM port, evidence checks, scoring
app/application/     Chat, criteria and CV use cases
app/infrastructure/  Ollama and OpenAI-compatible clients, PDF, SQLite
app/presentation/    Telegram router, handlers, formatting
```

Tests use fake LLM clients and run in CI on Python 3.13 and 3.14, with Ruff and mypy:

```bash
pip install -r requirements-dev.txt
python -m pytest -q
```

## Limitations

- No OCR: scanned PDFs without a text layer are rejected.
- A five-CV batch took roughly 8 to 27 minutes on a laptop.
- Demo-grade data handling: SQLite is not encrypted, and the bot has no access control or rate limiting. Do not use it with real applicants' data as it is. See [SECURITY.md](SECURITY.md) (Turkish).
- It supports a human reviewer and should not make hiring decisions on its own.

## Documentation (Turkish)

[Architecture](docs/ARCHITECTURE.md) · [LLM pipeline](docs/LLM_PIPELINE.md) · [Requirements to code and tests](docs/REQUIREMENTS_TRACEABILITY.md) · [Validation log](docs/VALIDATION.md) · [AI-assisted development](docs/AI_ASSISTED_DEVELOPMENT.md)
