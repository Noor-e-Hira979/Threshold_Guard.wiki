# ThresholdGuard

**An agentic AI security-governance system that decides how much autonomy to give AI agents during automated incident response.**

Instead of letting an autonomous security agent execute remediation actions directly, ThresholdGuard places a two-tier LLM review and a deterministic policy engine between every proposed action and its execution — evaluating whether that action is safe to run autonomously, even if the AI reasoning behind it has been manipulated.

## Quick Links
- [[Problem]] — the alert-fatigue vs. reckless-autonomy tension this project addresses
- [[Solution]] — how ThresholdGuard's governance layer works
- [[Architecture]] — full system design, module by module
- [[Agent Design]] — how the Red, Blue, and Adversarial agents work
- [[Tools & Tech Stack]] — everything used and why
- [[Installation]] — get it running locally
- [[Usage]] — how to run investigations and read results
- [[Development]] — build order, conventions, how to extend it
- [[Testing & Evaluation]] — real evaluation results with methodology
- [[Security Considerations]] — threat model, known limitations
- [[Roadmap]] — what's built vs. planned
- [[FAQ]]

## Status
**v1.2** — fully local (no hosted LLM APIs), two-tier Governor, deterministic OPA policy layer, Pattern Auditor for cumulative-risk detection, evaluated against jailbreak attempts, policy gap testing, and log injection attacks.
