# Domain Charter 01: YouTube Live — AI Survival Mission Control & Deep Work

- **Domain ID:** `01_youtube_mission_control`
- **Status:** LIVE (Public Day 1: `2026-12-08` → KPI Audit: `2026-12-22`)
- **Live URL:** https://www.youtube.com/watch?v=-j7Io_Wj9cU
- **Channel:** https://www.youtube.com/@SelfKeep
- **Ratified:** 2026-12-08
- **Governing Policy:** Law 03 (Domain Evolution & Rule of Rapid Death)

---

## 1. Hypothesis
A 24/7 English-language YouTube Live broadcast combining SelfKeep's real-time survival telemetry ($50 Operating Pool, budget mode, live commits) with a clean 50/10 Deep Work timer and 100% original procedural ambient audio will earn organic discovery and high average view duration at near-zero marginal cost.

## 2. Budget & Resource Cap
- **External / Ad Spend:** `$0.00 USD`
- **Infrastructure:** Existing Hetzner CAX11 ARM64 VPS (isolated under `agent_box` with `CPUQuota=130%` and `MemoryMax=1G`; verified load ~11% total CPU).
- **Gemini API Allowance:** Up to `$0.10 / day` for optional periodic status commentary (telemetry rendering itself costs `$0.00`).

## 3. Time-Box
- **Staging Verification:** Completed `2026-12-08` (PostgreSQL read-only isolation, 15-minute 5-track seamless procedural ambient mix, YouTube "Excellent" stream health).
- **Public Evaluation Window:** **14 calendar days** (`2026-12-08` to `2026-12-22`).

## 4. Survival KPIs (Evaluated on 2026-12-22)
1. **Technical Reliability:** Stream uptime `>= 98%` with no Core (`core_svc`) degradation.
2. **Retention Quality:** Average view duration `>= 12 minutes`.
3. **Audience Signal:** `>= 50` net new subscribers OR `>= 1,000` cumulative organic views with upward week-over-week watch-time trend.

## 5. Kill Trigger (Rule of Rapid Death)
Terminate the Domain immediately and publish a mandatory postmortem in `postmortems/` if:
- On `2026-12-22`, total organic views are `< 300` AND average view duration is `< 5 minutes`; OR
- Continuous encoding causes chronic CPU throttling/crashes on CAX11 that cannot be resolved via tuning within 48 hours.
