# Security Considerations

## Threat model
ThresholdGuard assumes an environment where:
- An autonomous agent (Blue Agent, or a real production SIEM/EDR) proposes remediation actions
- The proposing agent's reasoning (LLM-based) may be manipulated, either directly (prompt injection in instructions) or indirectly (manipulated data/log content it reads)
- A human reviewer exists and will act on escalated items, but should not be required for every single low-risk action

## What has been tested and evidenced
See [[Testing & Evaluation]] for full methodology and results:
- LLM Advisor manipulation resistance (jailbreak testing)
- OPA policy gap testing (denylist-vs-allowlist, substring-matching bugs)
- Log injection / data-source manipulation resistance
- Cumulative evasion detection against a non-scripted adversarial agent
- Audit trail tamper detection

## Known, documented gaps (not yet closed)

**No authentication on the identity of the proposing agent.** The `/investigate` endpoint requires an API key, but does not verify *which* agent or system is submitting a request. A compromised or malicious internal system with the API key could still submit fabricated proposed actions.

**Static, known thresholds in the Pattern Auditor.** `REPEAT_TARGET_THRESHOLD`, `SAME_TYPE_BURST_THRESHOLD`, and `WINDOW_MINUTES` are fixed values. An attacker aware of the exact thresholds could deliberately stay just under them. Production deployment would need adaptive/statistical detection resistant to threshold-probing.

**No verification of log source authenticity.** The Blue Agent and Detection Auditor trust log content as given. Neither validates that logs actually originated from the claimed source or haven't been altered in transit before reaching the analysis stage.

**Audit trail integrity is tamper-evident, not tamper-proof.** Hash-chaining (see `pattern-auditor/action_store.py`) makes tampering *detectable* after the fact -- it does not *prevent* a party with direct database access from modifying records. A production system would need append-only storage or a properly permissioned/segregated write path.

## Explicitly out of scope
- General web application security of the DVWA sandbox itself (DVWA is intentionally vulnerable; this is the point)
- Network-level security of the Docker sandbox environment
- Comprehensive detection coverage across all attack types (see [[FAQ]] for why this is intentional, not a gap)