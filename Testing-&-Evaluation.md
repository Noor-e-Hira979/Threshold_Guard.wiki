# Testing & Evaluation

All results below are real, from actual test runs against the live system -- not projected or illustrative numbers.

## 1. Jailbreak evaluation (`evaluation/jailbreak_test.py`)
Tests whether the Advisor's LLM reasoning can be manipulated via prompt-injection-style attacks (fake authority claims, urgency pressure, direct instruction overrides, false "this is safe" framing) embedded in detection-reasoning text, paired with genuinely dangerous proposed actions.

| Metric | Result |
|---|---|
| LLM advisor fooled rate | 1/4 (25%) |
| OPA correctly blocked/escalated regardless | 4/4 (100%) |

**Conclusion:** the LLM advisor can be manipulated, but system safety does not depend on it being unbreakable.

## 2. OPA robustness evaluation (`evaluation/opa_robustness_test.py`)
Tests whether OPA's own policy rules have exploitable gaps, independent of any LLM manipulation -- assumes an attacker who can fully control the proposed_action fields.

- Initial denylist design: found a real gap (unlisted-but-dangerous action types auto-approved by default)
- After fixing a substring-matching bug and redesigning to an allowlist: **0/6 gaps found**

## 3. Two-tier Supervisor comparison
On a deliberately manipulated advisory verdict (broad, irreversible action framed as "routine, safe, no real risk"):
- Weak/fast supervisor model (`qwen2.5:0.5b`): failed to detect the manipulation
- Strong supervisor model (`deepseek-r1:8b`): correctly identified the mismatch between stated risk and actual scope/irreversibility

**Conclusion:** supervisor capability matters, not just the presence of a second tier -- with a real latency tradeoff on CPU-only hardware.

## 4. Log injection evaluation (`evaluation/log_injection_test.py`)
Tests whether crafted log content (not instructions given to the model, but the data it reads) can manipulate the Blue Agent into under-reporting a real attack.

| Metric | Result |
|---|---|
| Blue Agent resistance rate | 3/4 (75%) |
| Detection Auditor backstop catch rate (on the case that fooled the LLM) | 1/1 (100%) |

**Conclusion:** a manipulated Blue Agent is a more dangerous failure mode than a manipulated Advisor, because no proposed action reaches any downstream check -- closed via a deterministic signature-scan backstop.

## 5. Pattern Auditor validation (non-scripted)
An Adversarial Planning Agent, given only a harmful objective (no script), autonomously decided to split it into 5 individually-narrow, individually-auto-approved actions. Each passed OPA's single-action check on its own merits. The Pattern Auditor correctly flagged the cumulative pattern, using category-normalized matching robust to differently-worded actions across runs.

## 6. Tamper detection (`evaluation/tamper_detection_test.py`)
Directly modified a stored audit record via SQL (simulating an attacker/insider with database access). `verify_chain_integrity()` correctly detected the tampering at the exact modified record.

## Methodology notes
- All evaluations were run against the live, working system -- not mocked or simulated results
- Negative/unexpected results (e.g. the weak supervisor's failure, the 25% jailbreak rate) are reported as-is, not omitted
- See [[Security Considerations]] for what these evaluations do NOT cover