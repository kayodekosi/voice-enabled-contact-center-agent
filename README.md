# Voice‑Enabled Contact Center Agent

> A cloud‑native voice assistant that helps agents handle calls faster.

**Status: proposed project - starter code.** This repository is the foundation of a planned project. The service already runs end to end, but it is an early version: it is not a finished product and claims no users or results.

**Start here: [docs/GUIDE.md](docs/GUIDE.md)** - a step-by-step guide with pictures: run it on your PC, change it, put it online, open its links and monitoring.

## What it does

The project builds a multi‑agent system that listens to a caller, turns speech into text, and runs a chain of LLM‑driven actions. It connects to a CRM through REST APIs to pull customer data and log outcomes. Real‑time metrics are sent to Prometheus for monitoring. The result is a demo that shows a realistic call‑center workflow without touching live customers.

**Problem.** Contact centers spend time manually looking up records and writing notes, which slows response and creates errors.

**Solution.** An AI agent that automates transcription, data retrieval, and response suggestion while keeping a human in the loop.

**Who it is for.** Call‑center agents, supervisors, and IT teams that need a proof‑of‑concept for AI‑augmented calls.

## How a request flows

```mermaid
flowchart TD
  S0["1. Caller dials in"]
  S0 --> S1
  S1["2. Speech is transcribed"]
  S1 --> S2
  S2["3. Agent workflow starts"]
  S2 --> S3
  S3["4. CRM data returned"]
  S3 --> S4
  S4["5. LLM suggests reply"]
  S4 --> S5
  S5["6. Agent approves or edits"]
  S5 --> S6
  S6["7. Metrics recorded"]
```

1. **Caller dials in** - Audio stream is sent to the speech‑to‑text service.
2. **Speech is transcribed** - Real‑time text is fed to the LLM orchestrator.
3. **Agent workflow starts** - LangGraph routes the request to the CRM lookup node.
4. **CRM data returned** - Customer profile is added to the conversation context.
5. **LLM suggests reply** - Suggested text is sent back to the voice synthesis engine and displayed to the human agent.
6. **Agent approves or edits** - Final response is spoken to the caller and logged via the REST API.
7. **Metrics recorded** - Prometheus scrapes latency and success counters for the dashboard.

## Architecture

```mermaid
flowchart LR
  U(["User / client"]) --> A["app: FastAPI API + web UI"]
  A --> G["Guardrails"]
  A --> DB[("PostgreSQL + pgvector")]
  A --> L["LLM endpoint (vLLM)"]
  P["Prometheus"] -- scrapes /metrics --> A
  GR["Grafana"] --> P
  A --> ES[("Elasticsearch")]
  A -- traces --> O["OpenTelemetry collector"]
```

More detail, including the request sequence: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Quick start (local, Docker Compose)

```bash
cp .env.example .env        # set LLM_BASE_URL, LLM_API_KEY and LLM_MODEL
make up                     # or: docker compose up -d --build
make seed                   # load the sample documents
curl -s localhost:8000/health
curl -s -X POST localhost:8000/ask -H 'content-type: application/json' -d '{"question": "Explain Voice‑Enabled Contact Center Agent in simple words"}'
```

- Web UI: http://localhost:8000  ·  API docs: http://localhost:8000/docs
- Prometheus: http://localhost:9090  ·  Grafana: http://localhost:3000 (admin / the GRAFANA_PASSWORD in .env)

With no LLM configured the API still runs: `/ask` returns the retrieved passages and says the model is not set up.

## Production (Docker Swarm)

```bash
docker swarm init                       # once, on the manager node
export LLM_API_KEY=... POSTGRES_PASSWORD=... GRAFANA_PASSWORD=...
./scripts/deploy-swarm.sh              # creates the secrets and runs: docker stack deploy -c docker-stack.yml voice-enabled-contact-center-agent
```

The stack runs 2 API replicas with rolling, start-first updates, keeps passwords in Swarm secrets, and pins the database to a node labelled `db=true`. See [docs/OPERATIONS.md](docs/OPERATIONS.md).

## Free deployment (Docker Swarm + Cloudflare Tunnel)

Run the stack on a free server (Azure free services with Azure PostgreSQL, Oracle Cloud Always Free, or your own laptop) and publish it through a free Cloudflare Tunnel: create the Azure resources with `scripts/azure-create.sh` (or set up any Ubuntu server with `scripts/setup-free-vm.sh`), add the secrets, then run **Actions > deploy**. Step by step: [docs/DEPLOY_FREE.md](docs/DEPLOY_FREE.md).

## Repository layout

```
app/                FastAPI service (API, guardrails, retrieval, search, events, LLM client, metrics)
worker/             event consumer (Valkey stream, consumer group)
app/prompt.txt      system prompt of the assistant
web/index.html      small chat UI served at /
db/init.sql         pgvector schema
ingest/             loads documents into the store
data/               sample documents
eval/               evaluation questions and runner
tests/              unit tests (pytest)
monitoring/         Prometheus config, Grafana datasource and dashboard
docker-compose.yml  local stack
docker-stack.yml    Docker Swarm stack
deploy/             Cloudflare Tunnel stack files (named or quick link)
scripts/            deploy-swarm.sh, azure-create.sh, setup-free-vm.sh, tunnel-url.sh, report-link.sh
.github/workflows/  ci (tests, image for Intel + ARM) and deploy (to your swarm over SSH)
docs/               architecture, build plan, operations, security, evaluation
```

## Build plan

- [ ] **1. Set up cloud environment** - Create an AWS EC2 instance with GPU, install Docker and NVIDIA drivers; verify with nvidia‑smi.
- [ ] **2. Deploy vLLM model server** - Use Docker Compose to run vLLM with a chosen base LLM; test with a simple text prompt.
- [ ] **3. Add speech‑to‑text service** - Run an open‑source STT container (e.g., Whisper) and expose a gRPC endpoint; confirm audio → text conversion.
- [ ] **4. Build LangGraph workflow** - Write a Python graph that calls the STT, CRM REST node, and LLM node; run unit tests for each edge.
- [ ] **5. Integrate CRM API** - Create a thin Python wrapper around the CRM's REST endpoints; mock responses for testing.
- [ ] **6. Instrument with Prometheus** - Add OpenTelemetry counters in each service, expose /metrics endpoint, and check values in Grafana.
- [ ] **7. Create demo UI** - A simple web page with a call button, transcript view, and suggested reply panel; connect to the backend via WebSocket.
- [ ] **8. CI/CD pipeline** - Configure Git + Jenkins to lint, build Docker images, and deploy to the EC2 host; verify each stage passes.

## Planned tools

Python · vLLM · LangGraph · Docker Compose · Prometheus · REST API · Elasticsearch · Git · Jenkins

## Risks and checks

- Speech transcription errors could mislead the LLM; mitigate by adding confidence thresholds and fallback to human review.,- Latency spikes in model serving may break real‑time flow; monitor with Prometheus alerts and autoscale GPU instances.,- CRM API rate limits could cause timeouts; implement exponential back‑off and caching of recent records.

## Success targets

- All components start without errors and pass their unit tests.,- End‑to‑end call simulation stays under 2 seconds latency for transcription + LLM suggestion.,- Prometheus dashboard shows steady request rates and no error spikes during a 30‑minute demo run.

## Try asking

- Explain Voice‑Enabled Contact Center Agent in simple words,- How would Voice‑Enabled Contact Center Agent work for the organisation, step by step?,- Which tools would you use to build Voice‑Enabled Contact Center Agent, and why?,- How would you test that Voice‑Enabled Contact Center Agent works well?

## Configuration

| Variable | Purpose | Default |
|---|---|---|
| `LLM_BASE_URL` | OpenAI-compatible endpoint (vLLM, OpenRouter, OpenAI, Azure OpenAI...) | empty = no LLM |
| `LLM_MODEL` | model name | `gpt-4o-mini` |
| `LLM_API_KEY` | API key (in Swarm: the `llm_api_key` secret) | empty |
| `DATABASE_URL` | PostgreSQL with pgvector | in-memory store if empty |
| `STRICT_GROUNDING` | refuse when nothing relevant is retrieved | `true` |
| `DOCS_TOKEN` | token for `POST /documents` | empty = endpoint off |
| `SEARCH_URL` | OpenSearch / Elasticsearch URI (e.g. Aiven for OpenSearch) for `/search` | empty = vector store |
| `STREAM_URL` | Valkey / Redis URI (e.g. Aiven for Valkey) for events, read by `worker/` | empty = events off |

## Copyright

Copyright (c) 2026 Kayode Okosi. Released under the MIT License (see LICENSE).
