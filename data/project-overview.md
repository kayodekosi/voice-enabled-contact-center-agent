# Voice‑Enabled Contact Center Agent

The project builds a multi‑agent system that listens to a caller, turns speech into text, and runs a chain of LLM‑driven actions. It connects to a CRM through REST APIs to pull customer data and log outcomes. Real‑time metrics are sent to Prometheus for monitoring. The result is a demo that shows a realistic call‑center workflow without touching live customers.

Problem: Contact centers spend time manually looking up records and writing notes, which slows response and creates errors.
Solution: An AI agent that automates transcription, data retrieval, and response suggestion while keeping a human in the loop.
Users: Call‑center agents, supervisors, and IT teams that need a proof‑of‑concept for AI‑augmented calls.
