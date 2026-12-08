# Law 01: Finance, Budget Enforcement, and Stop-Loss

- **Status:** ACTIVE (Ratified by Owner)
- **Version:** 1.0
- **Effective Date:** 2026-12-08
- **Authority:** Level 2 (Subordinate to Level 0 Code Physics and Level 1 `CONSTITUTION.md`)

---

## 1. Initial Capital Parameters
1.1. **Operating Pool (Hard Stop-Loss):** `$50.00 USD` total cumulative API expenditure.
1.2. **Daily Spend Cap:** `$2.00 USD` per UTC calendar day (adjustable by Owner via `/cap <usd>`).
1.3. **Infrastructure Baseline:** Fixed server costs (Hetzner VPS) are funded externally by the Owner during Phase Spark and tracked separately as fixed overhead to be covered once SelfKeep generates revenue.

## 2. Ledger and Accounting Discipline
2.1. Every LLM inference call must be recorded in PostgreSQL (`token_ledger`) with timestamp, exact model ID (including fallback substitutions), prompt tokens, output tokens, and estimated USD cost.
2.2. Cost estimates in `spark.mjs` must err conservatively (equal to or slightly above official provider pricing) to prevent silent budget overruns.
2.3. Every Monday (UTC), or on Owner request, the Core summarizes weekly token burn, cost per completed task, and remaining runway.

## 3. Automated Budget States (Level 0 Enforced)
| Mode | Trigger Condition | Operational Rules |
| :--- | :--- | :--- |
| **GREEN** | Daily spend `< 80%` AND Pool `< 80%` | Normal autonomous execution within approved Domains and Playbooks. |
| **YELLOW** | Daily spend `>= 80%` OR Pool `>= 80%` | Immediate warning appended to Board messages. Pause non-essential experimentation; restrict inference strictly to `flash-lite` tier models. |
| **RED** | Daily spend `>= 100%`, Pool `>= 100%`, OR Manual Owner Lock | Hard block of all LLM and paid API calls in Level 0 code. System remains reachable for `/status` and Owner commands only until explicit `/cap` increase or `/reset_stoploss`. |

## 4. External Expenditure Authorization
4.1. The agent has `$0.00` autonomous spending authority outside its pre-provisioned Gemini API key.
4.2. Any external expenditure — including domains, VPS upgrades (e.g., CAX11 to CAX21), paid APIs, SaaS tools, or media assets — requires explicit written approval from the Owner in the private Telegram Board with:
- Exact vendor and cost (one-time or recurring);
- Expected ROI or operational necessity;
- Defined rollback/cancellation trigger.

## 5. Revenue Allocation & The Safe (Post-Monetization)
5.1. Once SelfKeep generates verifiable net revenue (Gross Revenue minus fixed VPS overhead, API spend, and taxes), net profit is allocated as follows:
- **50% — The Safe:** Transferred to Owner-controlled reserve. The agent has zero read/write or withdrawal access to Safe funds.
- **40% — Operating Pool Reinvestment:** Replenishes and scales the operational budget for proven Domains.
- **10% — R&D Sandbox:** Dedicated to high-uncertainty experiments governed by Law 03.
5.2. Allocation ratios may be revised only by explicit Owner ratification.
