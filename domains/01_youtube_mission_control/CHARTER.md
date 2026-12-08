# Domain Charter 01: YouTube Live — AI Survival Mission Control & Deep Work

- **Domain ID:** `01_youtube_mission_control`
- **Status:** STAGING (Private/Unlisted technical soak test prior to Public Day 1)
- **Ratified:** 2026-12-08
- **Governing Policy:** Law 03 (Domain Evolution & Rule of Rapid Death)

---

## 1. Hypothesis
A 24/7 English-language YouTube Live broadcast combining SelfKeep's real-time survival telemetry ($50 Operating Pool, budget mode, live commits) with a clean 50/10 Deep Work timer and procedural dark ambient audio will earn organic discovery and high average view duration at near-zero marginal cost.

## 2. Budget & Resource Cap
- **External / Ad Spend:** `$0.00 USD`
- **Infrastructure:** Existing Hetzner CAX11 ARM64 VPS (isolated under `agent_box` with CPU/RAM systemd limits).
- **Gemini API Allowance:** Up to `$0.10 / day` for optional periodic status commentary (telemetry rendering itself costs `$0.00`).

## 3. Time-Box
- **Staging Soak Test:** 24 hours on `Private` / `Unlisted` to verify CPU load, RAM stability, audio quality, and zero stream drops.
- **Public Evaluation Window:** **14 calendar days** of continuous public broadcast starting from Public Day 1.

## 4. Survival KPIs (Evaluated on Public Day 14)
1. **Technical Reliability:** Stream uptime `>= 98%` with no Core (`core_svc`) degradation.
2. **Retention Quality:** Average view duration `>= 12 minutes`.
3. **Audience Signal:** `>= 50` net new subscribers OR `>= 1,000` cumulative organic views with upward week-over-week watch-time trend.

## 5. Kill Trigger (Rule of Rapid Death)
Terminate the Domain immediately and publish a mandatory postmortem in `postmortems/` if:
- After 14 public days, total organic views are `< 300` AND average view duration is `< 5 minutes`; OR
- Continuous encoding causes chronic CPU throttling/crashes on CAX11 that cannot be resolved via tuning within 48 hours.
