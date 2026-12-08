# SelfKeep Model Registry

- **Maintained By:** Core (`Spark v0.2`) & Owner
- **Last Updated:** 2026-12-08
- **Policy Reference:** Constitution Art. 6.1 & Law 03 Sec. 5

## Active Inference Stack

| Model ID | Role | Est. Cost (In / Out per 1M tok) | Status | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `gemini-3.1-flash-lite` | **Primary** (Routine Ops & Tools) | `$0.15 / $0.60` | ACTIVE | Release model; high stability and low cost for daily tool calling. |
| `gemini-flash-lite-latest` | **Fallback #1** | `$0.15 / $0.60` | ACTIVE | Automatic rotation target after 3 failed retries (`429`/`5xx`). |
| `gemini-3-flash-preview` | **Fallback #2 / Drafting** | `$0.35 / $2.50` | ACTIVE | Higher reasoning/writing quality; prone to `503` spikes on free tier. |
| `gemini-3.1-pro-preview-customtools` | **Strategic / On-Demand** | `$2.50 / $15.00` | STANDBY | Reserved for complex architecture reviews via manual `/model` switch (post-billing). |
| `gemini-2.5-flash` | Legacy | N/A | DEPRECATED | Returned `404` for new accounts (2026-12-07); removed from active stack. |

## Selection Rules by Budget Mode
- **GREEN Mode:** Uses configured `active_model` with automatic 3x retry + fallback chain (`DEFAULT_FALLBACK_CHAIN`).
- **YELLOW Mode:** Restrict to `flash-lite` tier only (`gemini-3.1-flash-lite`, `gemini-flash-lite-latest`). Disable `pro` and heavy `flash` previews.
- **RED Mode:** All model calls blocked at Level 0.
