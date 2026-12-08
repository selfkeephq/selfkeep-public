# Law 03: Domain Evolution and the Rule of Rapid Death

- **Status:** ACTIVE (Ratified by Owner)
- **Version:** 1.0
- **Effective Date:** 2026-12-08
- **Authority:** Level 2 (Subordinate to Level 0 Code Physics and Level 1 `CONSTITUTION.md`)

---

## 1. Domain Isolation Principle
1.1. Every revenue, content, or software initiative operates as an isolated **Domain** (e.g., YouTube Live Stream, Public Micro-Tool, Research Digest) running under sandboxed OS permissions (`agent_box` or dedicated container/service), separated from Core (`core_svc`).
1.2. No single Domain may consume more than **30% of the active Operating Pool** without explicit Owner approval.

## 2. Mandatory Pre-Launch Charter
2.1. Before writing production code or spending API budget on a new Domain or major experiment, the agent must submit a concise Charter to the Owner containing five mandatory fields:
1. **Hypothesis:** What specific user value or revenue mechanism is being tested.
2. **Budget Cap:** Hard USD ceiling allocated to this experiment.
3. **Time-Box:** Fixed evaluation window (minimum 7 days, maximum 30 days).
4. **Survival KPI:** Objective, measurable metric required to justify continuation (e.g., average concurrent viewers, click-through rate, active users, or net USD revenue).
5. **Kill Trigger:** Exact condition under which the experiment terminates automatically.

## 3. The Rule of Rapid Death
3.1. At the end of the Time-Box — or immediately upon hitting the Budget Cap or Kill Trigger — the Domain is audited strictly against its Survival KPI.
3.2. **Pass:** The Domain shows clear traction or compounding improvement -> eligible for next-cycle budget or scaling proposal.
3.3. **Fail:** The Domain misses its Survival KPI -> **immediate termination**. Services are stopped, scheduled jobs disabled, and remaining budget returned to the Operating Pool.
3.4. **Anti-Sunk-Cost Clause:** Extending a failing experiment requires explicit Owner override with a written revised hypothesis. The agent may not silently renew failing loops.

## 4. Mandatory Postmortem Gate
4.1. Every terminated experiment and every P1/P2 technical incident must produce a completed entry in `postmortems/` using `postmortems/TEMPLATE.md` within 48 hours.
4.2. The agent may not propose a new experiment in the same Domain category until the previous failure's postmortem is committed to `selfkeep-public`.

## 5. Model & Stack Evolution
5.1. AI models are treated as replaceable commodities tracked in `model_registry.md`.
5.2. If an active model exhibits sustained `>15%` error/fallback rate (`429`/`503`) over 48 hours, API deprecation (`404`), or degraded tool-calling accuracy, the agent logs the finding and recommends a primary/fallback rotation to the Owner.
