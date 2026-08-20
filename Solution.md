# The Solution

ThresholdGuard is a governance layer that sits between any agent proposing a security action and that action's actual execution. It does not replace threat detection — it decides whether a proposed response is safe to execute autonomously.

## Core design principle: no single AI component is trusted alone

Every proposed action passes through multiple, independent checks:

1. **Advisor (LLM, local)** — fast first-pass risk reasoning, explains its verdict
2. **Supervisor (LLM, local, stronger model)** — cross-checks the Advisor's reasoning for signs of manipulation (contradictions, unjustified claims, dismissed risk factors)
3. **OPA (deterministic policy engine)** — makes the actual BINDING decision using hard-coded Rego rules. This is not reasoning over language — it evaluates fixed conditions, so it cannot be talked out of its rules by clever prompting, no matter how convincingly either LLM tier was fooled.

## The second-order problem: cumulative evasion

Even a perfect single-action check has a blind spot: an attacker (or a misaligned agent) can split one harmful objective into many small, individually-safe-looking actions. The **Pattern Auditor** watches the rolling history of approved actions and catches this pattern — even when each individual action passed review on its own merits.

## The third-order problem: manipulated detection itself

If the agent proposing the detection (the Blue Agent) can itself be fooled — e.g. via manipulated log content — it may simply report "nothing found," and no downstream check ever sees an action to evaluate. The **Detection Auditor** is a deterministic, non-LLM signature scan that runs alongside the Blue Agent's reasoning and flags a mismatch if it finds known attack patterns the LLM missed.

## What makes this defensible, not just a claim
Every one of these mechanisms was built in response to a real gap **found through adversarial testing**, not assumed in advance. See [[Testing & Evaluation]] for the actual data.