# Roadmap

## Done (v1.2)
- [x] Sandboxed Docker target (DVWA + OPA)
- [x] Red Agent + autonomous Adversarial Planning Agent
- [x] Custom, dependency-free Blue Agent (dual scenario: SQLi + RoguePlanet/CVE-2026-50656)
- [x] Two-tier Governor (Advisor + Supervisor), fully local via Ollama
- [x] OPA deterministic policy enforcement, allowlist design, gap-tested
- [x] Pattern Auditor with category-normalized cumulative-risk detection
- [x] Detection Auditor (deterministic backstop for the Blue Agent)
- [x] Hash-chained, tamper-evident audit trail
- [x] Backend API with authentication
- [x] Frontend dashboard + public-facing site
- [x] Full local migration -- zero hosted LLM API calls anywhere
- [x] Jailbreak, OPA robustness, log injection, and tamper-detection evaluations, all with real quantified results

## Planned

**Escalation workflow / human-in-the-loop queue.** Currently, "escalate" is a label in the data with no dedicated interface for a human reviewer to act on it. Needs a real queue view, approve/reject actions, and a feedback loop back into the system.

**Adaptive Pattern Auditor thresholds.** Move from fixed thresholds to statistical/adaptive detection resistant to an attacker probing for the exact cutoff values.

**Log source authenticity verification.** Cryptographic signing or a trusted ingestion pipeline so the Blue Agent isn't blindly trusting arbitrary log content.

**Append-only / properly segregated audit storage.** Move beyond SQLite hash-chaining (tamper-evident) toward genuinely tamper-resistant storage.

**GPU-accelerated inference.** Current CPU-only inference means the Supervisor tier can take several minutes per call. Production deployment would need dedicated hardware for consistent response times.

**Expanded evaluation suite.** More jailbreak/injection test cases, broader coverage of action types and attack scenarios beyond the current two (SQLi, RoguePlanet).

**Observability tracing** (e.g. Arize Phoenix) for full visibility into every agent hop during a pipeline run, useful for debugging and for demonstrating the system's reasoning to a non-technical reviewer.

## Explicitly not planned
**Comprehensive threat detection.** ThresholdGuard is a governance layer, not a detection engine -- it evaluates whether a proposed action (from any source) is safe to execute, regardless of what detected the underlying threat. Expanding detection breadth is a different, much larger problem already addressed by dedicated SIEM/EDR products. See [[FAQ]].