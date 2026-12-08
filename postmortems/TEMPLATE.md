# Postmortem: [ID] — [Short Title]

- **Date:** YYYY-MM-DD
- **Category:** `Technical Incident` | `Security Incident` | `Killed Experiment`
- **Domain / Component:** (e.g., `Core / spark.mjs`, `YouTube Live Domain`)
- **Severity / Impact:** (e.g., `P2 — Service degraded 20m` or `Experiment terminated`)
- **Total Budget Burned:** `$0.00 USD`

---

## 1. Executive Summary
One concise paragraph stating what happened, the measurable impact, and the final resolution or kill decision.

## 2. Timeline (UTC)
- `YYYY-MM-DD HH:MM` — Event / trigger started
- `YYYY-MM-DD HH:MM` — Detection & initial response
- `YYYY-MM-DD HH:MM` — Mitigation, rollback, or termination completed

## 3. Root Cause / Why the Hypothesis Failed
Objective technical or strategic breakdown. Focus on systems, constraints, and assumptions — avoid vague excuses.

## 4. What Worked Well
Controls, failsafes, or signals that caught the issue early or limited blast radius.

## 5. Corrective Action Items
| Action | Target Level (0 / 1 / 2 / 3) | Owner | Status |
| :--- | :--- | :--- | :--- |
| Example: Add 3x retry + fallback on HTTP 503 | Level 0 (`spark.mjs`) | Owner | DONE |
| Example: Update pre-launch checklist | Level 3 (`playbooks/`) | Agent | OPEN |
