# Architecture - Voice‑Enabled Contact Center Agent

## Components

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

- **app** (FastAPI): `/ask`, `/documents`, `/health`, `/metrics` and the web UI. Stateless, so Swarm can run several replicas.
- **Guardrails** (`app/guardrails.py`): input length and prompt-injection checks before the model; grounding and empty-answer checks after it.
- **Retriever** (`app/retrieval.py`): stores passages with a 256-dimension embedding in PostgreSQL + pgvector (or in memory for tests). The built-in hashing embedder needs no external service; swap in a real embedding model for production quality.
- **LLM client** (`app/llm.py`): any OpenAI-compatible chat endpoint, including the optional vLLM service (GPU profile).
- **Monitoring**: Prometheus scrapes `/metrics`; Grafana ships with a dashboard for request rate, latency and refusals.
- **Elasticsearch**: full-text search over the same documents (keyword side of hybrid search).
- **OpenTelemetry collector**: receives traces from the app.

## Request flow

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

## Request sequence

```mermaid
sequenceDiagram
  participant U as User
  participant A as API
  participant G as Guardrails
  participant R as Retriever (pgvector)
  participant L as LLM
  U->>A: POST /ask {question}
  A->>G: check_input()
  alt unsafe or out of scope
    G-->>A: refuse
    A-->>U: refusal (logged)
  else allowed
    A->>R: search(question, k)
    R-->>A: top-k passages
    A->>L: system prompt + passages + question
    L-->>A: draft answer
    A->>G: check_output()
    A-->>U: answer + sources
  end
```

---
Copyright (c) 2026 Kayode Okosi.
