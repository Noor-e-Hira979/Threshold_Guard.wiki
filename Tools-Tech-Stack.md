# Tools & Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Sandboxed target | DVWA (Docker) | Free, purpose-built vulnerable app for security testing |
| Policy engine | Open Policy Agent (Rego), Dockerized | Industry-standard deterministic policy evaluation, not an LLM |
| LLM runtime | Ollama | Fully local inference, no data leaves the machine |
| Advisor model | `qwen2.5-coder:7b-instruct-q4_0` | Fast, capable enough for first-pass reasoning, fits on CPU-only hardware |
| Supervisor model | `deepseek-r1:8b` | Stronger reasoning model, used specifically to cross-check the Advisor |
| Blue Agent | Custom Python (direct Ollama API calls) | Migrated off CrewAI/litellm after a persistent multi-turn tool-calling compatibility bug |
| Storage | SQLite | Sufficient for the action history + hash-chain at this scale |
| Backend | FastAPI | Async-friendly, auto-generates interactive API docs, simple API-key auth |
| Frontend | React + Vite + Tailwind CSS v4 | Component-based dashboard and public site |

## Why fully local, no hosted LLM APIs
Every log line, proposed action, and piece of potentially sensitive incident data stays on the machine. For a security governance tool specifically, sending this data to a third-party hosted API would be a real trust/compliance concern for any organization that would deploy it. See [[Security Considerations]].

## Known hardware constraint
All LLM inference runs on CPU-only, memory-constrained development hardware (no GPU). This means:
- Supervisor calls can take 2-5+ minutes
- Running the full pipeline concurrently with Docker, a browser, and an IDE can exceed available RAM, causing timeouts (handled via fail-safe defaults, not silent failures)

This is documented, not hidden — see [[Roadmap]] for the production path (GPU-accelerated inference).