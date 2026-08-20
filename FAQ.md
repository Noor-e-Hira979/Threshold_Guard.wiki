# FAQ

**Does ThresholdGuard detect all types of cyberattacks?**
No, and it isn't meant to. ThresholdGuard is a governance layer, not a detection engine. It evaluates whether a *proposed action* (from any source -- the included Blue Agent, or a real production SIEM/EDR) is safe to execute autonomously. Detection breadth is a separate, much larger problem already addressed by dedicated products (CrowdStrike, SentinelOne, etc.). The Blue Agent's two test scenarios (SQL injection, RoguePlanet/CVE-2026-50656) exist to generate realistic proposed actions for testing the Governor -- they are the test harness, not the product's real detection engine.

**Why build a Red Agent and Blue Agent if the real product is just the Governor?**
In a real deployment, an organization's existing detection/response tooling plays the Blue Agent's role. The Red and Blue agents in this repo exist to prove the Governor works against realistic, non-trivial inputs -- including a genuinely autonomous adversarial agent, not scripted test cases.

**Isn't "autonomous purple teaming" already a crowded space?**
Yes -- and ThresholdGuard deliberately doesn't compete there. The purple-team loop (attack -> detect -> auto-remediate) is a well-covered pattern (see e.g. published autonomous red/blue research and commercial SOC automation platforms). ThresholdGuard's actual contribution is narrower: the Governor's cumulative-evasion detection (Pattern Auditor) and the multi-layer manipulation-resistance design (LLM tiers backed by a deterministic policy engine), evidenced with real adversarial testing rather than claimed as novel on the whole loop.

**Why local LLMs instead of a hosted API like Groq or OpenAI?**
Every log line and proposed action potentially contains sensitive incident data. For a security governance tool, sending this to a third-party API is a real trust/compliance concern. All inference (Advisor, Supervisor, Blue Agent, classifiers) runs locally via Ollama -- nothing leaves the machine.

**Why two LLM tiers instead of one strong model?**
Even a very strong model is still probabilistic and theoretically manipulable -- no LLM comes with a guarantee against adversarial prompting. The two-tier design (fast Advisor, stronger Supervisor cross-check) adds defense-in-depth, but the actual non-negotiable safety guarantee comes from OPA, which isn't an LLM at all. See [[Solution]].

**What happens if the Supervisor times out?**
It fails safe -- defaults to recommending escalation rather than silently skipping the check or defaulting to approval. This has been directly observed and documented during development under resource-constrained conditions (see [[Testing & Evaluation]] and [[Development]]).

**Can this be used commercially / is it a startup?**
This is an evaluated prototype (v1.2), built as a capstone project with real technical depth and evaluation data. It is not yet a commercial product -- see [[Roadmap]] for the gap between current state and production readiness.