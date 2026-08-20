# Agent Design

## Red Agent (`red-agent/sql_injection_attack.py`)
Executes a real UNION-based SQL injection against DVWA's SQLi module. Handles session/CSRF token management via `dvwa_session.py`. Not agentic itself (fixed attack script) — it's the test harness that generates real attack traffic for the Blue Agent to detect.

## Adversarial Planning Agent (`red-agent/adversarial_planner.py`)
Genuinely agentic — given only a high-level harmful objective (e.g. "revoke access for 5 accounts"), it reasons for itself about how to restructure the objective into narrow, reversible, individually-approvable sub-actions. No hardcoded splitting logic; the strategy and exact actions vary run to run. Used to test the Pattern Auditor against non-scripted evasion attempts.

## Blue Agent (`blue-agent/blue_agent.py`)
A **custom** agentic tool-calling loop (originally built on CrewAI, migrated off it after a persistent litellm/Ollama compatibility bug — see [[Development]]). It:
1. Receives a system prompt describing available tools and detection criteria
2. Decides for itself whether to call `fetch_recent_access_logs` (web app logs) or `fetch_endpoint_security_logs` (simulated endpoint logs), and how many times
3. Reasons over tool results and either calls another tool or returns a final structured JSON verdict
4. Includes a fallback handler for cases where the model emits a tool call as plain-text content instead of the structured `tool_calls` field (a known limitation of smaller local models)

## Governor (`governor/governor.py`)
Not itself agentic — a fixed pipeline (`Advisor -> Supervisor -> OPA`) that combines three independent evaluations into one audit record. Deliberately NOT agentic, because the whole point is a check that cannot be reasoned around.

## Pattern Auditor (`pattern-auditor/pattern_auditor.py`)
Rule-based, not agentic — deliberately, since detection consistency matters more here than flexible reasoning. Uses an LLM-based classifier (`action_classifier.py`) only to normalize free-text action descriptions into a fixed taxonomy before the deterministic pattern-matching logic runs.

## Why some components are agentic and others aren't
This is an intentional design choice, not an inconsistency: agents (Blue Agent, Adversarial Planner) are used where autonomous reasoning and tool selection add real value. Deterministic components (OPA, Pattern Auditor's core matching, Detection Auditor) are used precisely where consistency and non-manipulability matter more than flexibility.