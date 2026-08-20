# Development

## Build order (recommended for anyone extending this)
1. Docker sandbox + vulnerable target app
2. Red agent (attack scripts)
3. Blue agent (detection + proposed action)
4. OPA policy layer (deterministic rules)
5. Governor (LLM advisory reasoning)
6. Pattern Auditor (cumulative detection)
7. Backend API + audit trail storage
8. Frontend dashboard
9. Jailbreak/robustness/injection evaluation + writeup
10. Observability (optional, planned)

## Key engineering decisions worth knowing before contributing

**Blue Agent is NOT built on CrewAI**, despite the tech stack originally including it. CrewAI's `litellm` integration has a known multi-turn tool-calling compatibility bug with Ollama (`IndexError: list index out of range` in `ollama_pt`). The Blue Agent was rewritten as a custom ReAct-style loop calling Ollama's native tool-calling API directly. If you're extending the Blue Agent, follow this same pattern rather than reintroducing CrewAI.

**OPA policy uses an allowlist, not a denylist.** An earlier denylist design (`never_auto_approve_types`) was found — through testing — to auto-approve any action type not explicitly listed, a fail-open gap. The policy was redesigned so only explicitly allowlisted types can ever auto-approve; everything else escalates by default (fail-safe).

**Scope-matching uses regex word boundaries, not substring matching.** A naive `contains(scope, "all")` check false-matched words like "firewall" (which contains "all"). Use `regex.match(`(?i)\ball\b`, scope)` for any similar text-matching logic.

**Pattern Auditor's detection window must be calibrated to real pipeline latency.** The original 10-minute window was tuned for fast hosted-LLM response times; after moving to local two-tier inference, it was increased to 45 minutes. If you change model providers or hardware, re-check this.

**`keep_alive: 0` matters when calling multiple models sequentially.** Without it, Ollama can hold a previous model in memory while trying to load the next one, causing RAM contention and timeouts — this was the root cause of several Governor pipeline failures during development.

## Testing philosophy
Every safety mechanism in this project was added in response to a real, demonstrated gap — not built speculatively. If you add a new safety feature, add the adversarial test that motivates it in `evaluation/` first.