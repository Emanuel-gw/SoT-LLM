# SoT-LLM — Stateless Local LLM & Grounded Research Engine

Standalone, zero-memory local LLM runner, intent router, and multi-source citation verifier.
Decoupled from `Source-Of-Truth` (Lisp Core) and `SoT-Web` (HTML/MCP Bridge).

## Components
- `runner/` — Local `llama-server` launcher (`start-runner.sh`, `start-embedder.sh`) & GGUF models.
- `searxng/` — Local SearXNG metasearch Docker Compose (`127.0.0.1:8888`).
- `trusted_sources.txt` — Trust-scored verified domains (encyclopedias prioritized over paper repos).
- `scripts/verify-claim.py` — Multi-source fact verification & Markdown guide synthesis (`--json`, `--sexp`, `--stream`).
- `scripts/translate-query.py` — 3-way intent router (`FACT` / `EXPLAIN` / `VERIFY`) + triple translator.
- `scripts/model-manager.py` — List and hot-switch GGUF models (`list`, `current`, `switch`).
- `scripts/passage-vectors.py` — Optional SQLite semantic vector sidecar.

## Quick Start
```bash
# Start local SearXNG + llama-server
bash searxng/start-searxng.sh
bash runner/start-runner.sh

# Run standalone verification
python3 scripts/verify-claim.py "Where was Marie Curie born?"
python3 scripts/translate-query.py "Is Pluto a planet?"
python3 scripts/model-manager.py list
```
