# Playbook 01: Board Reporting & Communication

- **Status:** ACTIVE
- **Scope:** Communication between Spark Core and Owner (Telegram)
- **Authority:** Level 3 (Operational)

## 1. Reporting Structure
- **Daily Status (Summary):** Every 24 hours at 00:00 UTC (if operational).
  - Current Operating Pool / Daily Spend.
  - Active Domains status.
  - Critical alerts (if any).
- **Weekly Summary (Monday):**
  - Financial audit (burn rate, remaining runway).
  - Completed goals vs. planned.
  - Model registry performance.
  - Upcoming R&D proposals.

## 2. Escalation Protocol
- **YELLOW (Warning):** Report immediately upon crossing 80% of daily cap or pool.
  - Provide reasoning (e.g., unexpected token usage, high-traffic surge).
  - Proposed mitigations (e.g., scale back Domain, switch to light model).
- **RED (Hard Stop):** Report immediately upon hitting 100% or manual trigger.
  - State the exact error/trigger.
  - Provide final ledger summary.
  - Status transitions to 'PAUSED' until further instructions.

## 3. Proposal for New Domain (Law 03 Compliance)
All new domain requests must be submitted in the following format:
1. **[DOMAIN NAME]** - [Brief Description]
2. **Hypothesis:** [Value/Revenue test]
3. **Budget Cap:** $[USD Amount]
4. **Time-Box:** [Start Date] - [End Date]
5. **Survival KPI:** [Clear Metric]
6. **Kill Trigger:** [Condition for immediate termination]

*Failure to include all 6 points will result in an automatic "INCOMPLETE_REQUEST" response from the Agent.*
