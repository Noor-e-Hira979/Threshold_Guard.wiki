# The Problem

Autonomous security agents are increasingly expected to detect and remediate threats without waiting for a human — driven by real, well-documented alert fatigue in SOC (Security Operations Center) teams. But this creates a new, largely unaddressed risk: **nobody has solved how much autonomy is actually safe to grant an AI agent.**

- Give an agent too much authority → one wrong action can cascade into an outage or a breach
- Give it too little → you're back to the slow, manual-review bottleneck autonomous agents were meant to fix

Most current "agentic security" products (autonomous SOC platforms, auto-remediation tools) focus on **detecting faster and acting faster**. Almost none of them focus on the layer underneath that promise: **deciding whether a given AI-proposed action is trustworthy enough to execute without a human in the loop.**

ThresholdGuard treats that as the actual research question — not "how do we detect more attacks," but "how do we know when it's safe to let an AI act on what it detected."

## Why this matters now
As agentic AI adoption accelerates in cybersecurity, the failure modes are shifting:
- **Model manipulation** — an LLM's reasoning can be tricked via prompt injection, fake authority claims, or urgency pressure
- **Evasion via decomposition** — a harmful objective can be split into many small, individually-approved actions that evade single-action review
- **Silent failure** — a manipulated detection agent can simply report "nothing found," leaving no proposed action for any downstream safety check to even evaluate

These are the specific failure modes ThresholdGuard is built and evaluated against.