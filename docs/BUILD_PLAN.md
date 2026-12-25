# Build plan - Voice‑Enabled Contact Center Agent

Tick each step when its check passes.

## 1. Set up cloud environment,,Create an AWS EC2 instance with GPU, install Docker and NVIDIA drivers; verify with nvidia‑smi.,,- [ ] Done,- [ ] Check passed,
## 2. Deploy vLLM model server,,Use Docker Compose to run vLLM with a chosen base LLM; test with a simple text prompt.,,- [ ] Done,- [ ] Check passed,
## 3. Add speech‑to‑text service,,Run an open‑source STT container (e.g., Whisper) and expose a gRPC endpoint; confirm audio → text conversion.,,- [ ] Done,- [ ] Check passed,
## 4. Build LangGraph workflow,,Write a Python graph that calls the STT, CRM REST node, and LLM node; run unit tests for each edge.,,- [ ] Done,- [ ] Check passed,
## 5. Integrate CRM API,,Create a thin Python wrapper around the CRM's REST endpoints; mock responses for testing.,,- [ ] Done,- [ ] Check passed,
## 6. Instrument with Prometheus,,Add OpenTelemetry counters in each service, expose /metrics endpoint, and check values in Grafana.,,- [ ] Done,- [ ] Check passed,
## 7. Create demo UI,,A simple web page with a call button, transcript view, and suggested reply panel; connect to the backend via WebSocket.,,- [ ] Done,- [ ] Check passed,
## 8. CI/CD pipeline,,Configure Git + Jenkins to lint, build Docker images, and deploy to the EC2 host; verify each stage passes.,,- [ ] Done,- [ ] Check passed,
---
Copyright (c) 2026 Kayode Okosi.
