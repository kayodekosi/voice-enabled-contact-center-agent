# Evaluation - Voice‑Enabled Contact Center Agent

`eval/questions.jsonl` holds questions with the expected behaviour (`answer` or `refuse`). `make eval` runs them against the API and reports the pass rate and latency.

## Success targets from the proposal

- [ ] All components start without errors and pass their unit tests.,- [ ] End‑to‑end call simulation stays under 2 seconds latency for transcription + LLM suggestion.,- [ ] Prometheus dashboard shows steady request rates and no error spikes during a 30‑minute demo run.

## Adding cases

Add one JSON object per line: `{"question": "...", "expect": "answer"}` or `{"question": "...", "expect": "refuse"}`. Keep at least 20 cases, including ones the assistant must refuse.

---
Copyright (c) 2026 Kayode Okosi.
