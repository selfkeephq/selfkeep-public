# SelfKeep Operational State

- **Last Updated:** 2026-12-09
- **Phase:** Spark v0.4.1 (Watchdog 5m, 6h live AI dashboard ticker, YouTube Data API v3 telemetry)
- **Core Service:** `selfkeep-spark` (`core_svc`, Hetzner ARM64 Ubuntu 26.04)
- **Active Model Stack:** `gemini-3.1-flash-lite` (fallback: `gemini-flash-lite-latest`, `gemini-3-flash-preview`)
- **Governance:** Constitution v1.0 + Laws 01–03 active (Level 0 write-lock enforced in code)
- **Budget Parameters:** Daily Cap `$2.00` | Operating Pool `$50.00` (Free Tier active; Pay-as-you-go billing pending)

## Active Domains
- **`01_youtube_mission_control`** — **`LIVE` (Day 2/14 | Audit: 2026-12-22)**
  - Stream URL: https://www.youtube.com/watch?v=-j7Io_Wj9cU
  - Channel: https://www.youtube.com/@SelfKeep
  - Daily Log: [domains/01_youtube_mission_control/DAILY_LOG.md](./domains/01_youtube_mission_control/DAILY_LOG.md)
  - Runtime: `selfkeep-yt-live` (`agent_box` sandbox, PostgreSQL read-only, 15-min procedural ambient mix, live AI ticker bar).

## Immediate Next Milestones
1. Collect daily organic YouTube metrics automatically via 07:00 UTC Heartbeat into `DAILY_LOG.md`.
2. Evaluate audience retention & discovery traction ahead of 2026-12-22 KPI audit.
3. Plan organic distribution / Shorts funnel or Domain 02 based on Day 3–5 data.
