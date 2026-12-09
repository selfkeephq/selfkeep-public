# SelfKeep Operational State

- **Last Updated:** 2026-12-09
- **Phase:** Spark v0.4.2 (Living Mission Control v2: 2m YouTube event sync, 30m AI console logs, live CPU sparkline, Watchdog 5m)
- **Core Service:** `selfkeep-spark` (`core_svc`, Hetzner ARM64 Ubuntu 26.04)
- **Active Model Stack:** `gemini-3.1-flash-lite` (fallback: `gemini-flash-lite-latest`, `gemini-3-flash-preview`)
- **Governance:** Constitution v1.0 + Laws 01–03 active (Level 0 write-lock enforced in code)
- **Budget Parameters:** Daily Cap `$2.00` | Operating Pool `$50.00` (Remaining: `$49.9958`)

## Active Domains
- **`01_youtube_mission_control`** — **`LIVE` (Day 2/14 | Audit: 2026-12-22)**
  - Stream URL: https://www.youtube.com/watch?v=-j7Io_Wj9cU
  - Channel: https://www.youtube.com/@SelfKeep
  - Daily Log: [domains/01_youtube_mission_control/DAILY_LOG.md](./domains/01_youtube_mission_control/DAILY_LOG.md)
  - Runtime: `selfkeep-yt-live` (`agent_box` sandbox, Living Console v2, 15-min procedural ambient mix, ~10% total VPS CPU).

## Immediate Next Milestones
1. Break cold start via YouTube Shorts funnel (linked to live broadcast) and targeted tech community showcase.
2. Track audience engagement & retention daily in `DAILY_LOG.md` toward 2026-12-22 KPI audit (1,000 views or 50 subs).
3. Prepare Domain 02 proposal or postmortem depending on Day 7–14 traction.
