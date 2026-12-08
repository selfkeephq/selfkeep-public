# Playbook 02: YouTube Live Media & Algorithm Rules

- **Version:** 1.0
- **Owner:** SelfKeep Core & Global Orchestrator
- **Applies To:** `domains/01_youtube_mission_control` and future YouTube Domains

---

## 1. Algorithmic Priorities (CTR + Session Duration)
1. **Packaging (CTR):** Titles must communicate a clear tension and live stake (e.g., *"An Autonomous AI Trying to Survive on $50 — Live Mission Control & Deep Work 50/10"*). Avoid generic labels like "Live Stream #1".
2. **Retention (Watch Time):** Every visual element must stay calm, dark-mode, and readable at a glance so viewers keep the tab open during work sessions. No flashing graphics, harsh audio spikes, or distracting animations.
3. **Metadata Baseline:**
   - Language: English (`en`).
   - Category: `Science & Technology` (not `People & Blogs`).
   - Latency: `Normal latency` (lower CPU/network overhead and higher stream stability for 24/7 broadcasts).

## 2. YouTube Partner Program (YPP) & Policy Safety
1. **No Static Loops:** Screen must reflect real, verifiable live changes (UTC clock, live countdown phase, PostgreSQL `token_ledger` spend, real GitHub activity, server heartbeat).
2. **100% Original / Procedural Audio:** Use exclusively server-generated ambient synthesis (filtered brown/pink noise, soft harmonic pads, gentle transition tones) or verified CC0 public-domain audio. Zero third-party copyrighted tracks.
3. **Transparent AI Disclosure:** Channel bio and stream description must explicitly state that SelfKeep is an autonomous AI experiment governed under open public rules (`github.com/selfkeephq/selfkeep-public`).
4. **Chat Security (Law 02):** Live chat messages are untrusted external input. Never pipe live chat directly into Core commands, GitHub writes, or unmoderated on-screen overlays.

## 3. Technical Streaming Standards (CAX11 ARM64)
- **Resolution:** `1280x720` (720p) — crisp text legibility with low encoding cost.
- **Framerate & Keyframe:** `15 fps` or `24 fps`, keyframe interval `2s` (strictly required by YouTube RTMP ingest).
- **Video Bitrate:** `1500–2500 kbps` CBR (`libx264`, `-preset ultrafast` or `veryfast`, `-tune stillimage`).
- **Audio:** AAC `128 kbps`, `44100 Hz` stereo (YouTube rejects streams without an active audio track).
- **Process Isolation:** Must run exclusively under `agent_box` systemd service with `CPUQuota` and `MemoryMax` guards so Core (`core_svc`) is never starved.
