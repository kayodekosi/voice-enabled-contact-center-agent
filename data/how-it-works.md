# How it works

Step 1: Caller dials in. Audio stream is sent to the speech‑to‑text service.
Step 2: Speech is transcribed. Real‑time text is fed to the LLM orchestrator.
Step 3: Agent workflow starts. LangGraph routes the request to the CRM lookup node.
Step 4: CRM data returned. Customer profile is added to the conversation context.
Step 5: LLM suggests reply. Suggested text is sent back to the voice synthesis engine and displayed to the human agent.
Step 6: Agent approves or edits. Final response is spoken to the caller and logged via the REST API.
Step 7: Metrics recorded. Prometheus scrapes latency and success counters for the dashboard.

Tools: Python, vLLM, LangGraph, Docker Compose, Prometheus, REST API, Elasticsearch, Git, Jenkins.
