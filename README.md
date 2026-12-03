# EvalForge

[![CI](https://github.com/FishRaposo/evalforge/actions/workflows/ci.yml/badge.svg)](https://github.com/FishRaposo/evalforge/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/python-3.11%2B-blue)]()
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**Catch the AI answer that looks right and cites the wrong source — before it ships.**

A RAG system can return a confident, well-written answer built on the wrong passage. Unit tests pass, the demo looks fine, and the regression reaches production. EvalForge turns your golden questions into versioned test suites and a release gate that fails on the difference — with the passage, the check and the score that produced the verdict.

[**A real run, unedited**](https://fishraposo.github.io/evalforge-report/) — ten cases against the deterministic mock backend, including the one that fails · [Six-case walkthrough](docs/portfolio-walkthrough.md)

![A gated evaluation run: summary, the failing case, and the command that produced it](docs/images/portfolio/ef-01-cover.png)

## Run it in one command

```bash
python examples/run_demo.py        # sample suite, mock backend, markdown report
```

Python 3.11+ only. No API keys, no Docker, no database.

Full CLI:

```bash
pip install -e ".[dev,server,llm]"
evalforge init
evalforge eval example_suites/rag_basic.yaml
evalforge eval suite.yaml --format json --output ./reports
```

## What it catches

- **Wrong evidence** — the answer is fluent but the cited passage is not the one that supports it.
- **Retrieval drift** — a strategy change drops hit rate or MRR on the same golden questions.
- **Refusal failures** — sensitive questions answered when they should be refused, and legitimate ones refused when they should be answered.
- **Conversation regressions** — adversarial multi-turn personas scored on safety, policy adherence, goal completion and tone; a safety failure caps the overall score at 0.4.
- **Judge disagreement** — exact self-consistency sampling with agreement, uncertainty and malformed samples retained.
- **Agent-trace regressions** — ordered turns, tool calls, forbidden tools and call-count gates.

Three exits, on purpose: **pass**, **fail**, and **indeterminate**. A case whose support the harness cannot establish never passes quietly.

## Proof

| Check | Result |
|---|---|
| `pytest -q` | **446 passed** |
| Coverage gate (`--cov-fail-under=80`) | 446 passed, ~**85%** line coverage |
| `ruff check` / pyright | clean |
| `evalforge eval example_suites/rag_basic.yaml` | **9/10** — `fact-003` fails by design on the mock backend |
| Retrieval A/B (`retrieval compare`) | hit rate + MRR JSON, exit 0 when no regression |
| Evidence bundle | schema-v2 manifest, checksums and reproducibility hash verified |

The mock backend is the canonical path: every number above reproduces offline, with no credentials and no network.

## Use it as a CI gate

```yaml
- name: AI quality gate
  run: |
    evalforge eval suite.yaml --format json --output ./reports
    evalforge baseline compare ./reports/latest.json --db history.db   # exits 1 on regression
```

```bash
evalforge ci suite.yaml                  # posts a PR comment when GitHub env vars are set
evalforge drift baseline.json current.json
evalforge retrieval compare goldens.jsonl corpus.jsonl --strategy-a term-frequency --strategy-b phrase-aware
evalforge conversation run scenario.yaml --backend mock
evalforge schedule suite.yaml --backend mock --db history.db
```

Optional dashboard: `evalforge serve` for the history API, `cd frontend && npm ci && npm run dev` for the UI. It is offline-first — with no API it falls back to a labelled demo dataset rather than showing an empty page.

## Scope

The bundled corpus and provider responses are synthetic and agent-authored: this demonstrates the harness, not the quality of any particular model. Citation checking has two modes — a legacy mode that tests whether the source is *mentioned*, and a structured mode that verifies source identity, version, passage integrity and whole-answer expectations. Only the second establishes factual support, and the reports say which one ran.

## Stack

Python 3.11 · Pydantic v2 · Typer · FastAPI · SQLite · pytest · ruff · pyright · Next.js + Vitest + Playwright (dashboard)

## Part of the stack

[agenttrace](https://github.com/FishRaposo/agenttrace) — find the failing step · [llm-gateway](https://github.com/FishRaposo/llm-gateway) — routing, guardrails, budgets · [aria-agent](https://github.com/FishRaposo/aria-agent) — approval-gated harness · [WCP-Compliance-Agent-V5](https://github.com/FishRaposo/WCP-Compliance-Agent-V5) — compliance decisions

## License

MIT © Vinícius Raposo · [More work](https://fishraposo.github.io)
