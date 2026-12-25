# Build plan

Step 1: Set up cloud environment. Create an AWS EC2 instance with GPU, install Docker and NVIDIA drivers; verify with nvidia‑smi.
Step 2: Deploy vLLM model server. Use Docker Compose to run vLLM with a chosen base LLM; test with a simple text prompt.
Step 3: Add speech‑to‑text service. Run an open‑source STT container (e.g., Whisper) and expose a gRPC endpoint; confirm audio → text conversion.
Step 4: Build LangGraph workflow. Write a Python graph that calls the STT, CRM REST node, and LLM node; run unit tests for each edge.
Step 5: Integrate CRM API. Create a thin Python wrapper around the CRM's REST endpoints; mock responses for testing.
Step 6: Instrument with Prometheus. Add OpenTelemetry counters in each service, expose /metrics endpoint, and check values in Grafana.
Step 7: Create demo UI. A simple web page with a call button, transcript view, and suggested reply panel; connect to the backend via WebSocket.
Step 8: CI/CD pipeline. Configure Git + Jenkins to lint, build Docker images, and deploy to the EC2 host; verify each stage passes.

Risks and checks: Speech transcription errors could mislead the LLM; mitigate by adding confidence thresholds and fallback to human review. Latency spikes in model serving may break real‑time flow; monitor with Prometheus alerts and autoscale GPU instances. CRM API rate limits could cause timeouts; implement exponential back‑off and caching of recent records.
Success targets: All components start without errors and pass their unit tests. End‑to‑end call simulation stays under 2 seconds latency for transcription + LLM suggestion. Prometheus dashboard shows steady request rates and no error spikes during a 30‑minute demo run.
