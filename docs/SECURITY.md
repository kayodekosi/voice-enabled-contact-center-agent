# Security - Voice‑Enabled Contact Center Agent

- Secrets never live in the repository: `.env` is git-ignored locally and Swarm secrets are used in production.
- `POST /documents` is off unless `DOCS_TOKEN` is set, and then needs that token.
- Prompt-injection patterns and over-long inputs are refused before the model is called; refusals are counted and logged without the raw text.
- With `STRICT_GROUNDING=true` the assistant refuses when nothing relevant was retrieved, instead of guessing.
- The container runs as a non-root user; the database is reachable only on the internal overlay network.

## Risks named in the proposal

- Speech transcription errors could mislead the LLM; mitigate by adding confidence thresholds and fallback to human review.,- Latency spikes in model serving may break real‑time flow; monitor with Prometheus alerts and autoscale GPU instances.,- CRM API rate limits could cause timeouts; implement exponential back‑off and caching of recent records.

---
Copyright (c) 2026 Kayode Okosi.
