# Calibration Run Status — `gemini-3.5-flash-lite` (2026-12-07)

## Environment & Configuration
- **Workspace:** `/workspaces/FX7-12-2026/Fxfx-main` (`FX7-12-2026`)
- **Provider:** `AI_PROVIDER=gemini` (Exclusive)
- **Model:** `GEMINI_MODEL=gemini-3.5-flash-lite`
- **Endpoint:** `POST http://127.0.0.1:3217/api/full-pipeline`
- **Final Result:** **10 / 10 briefs completed** (`HTTP 200`, `pipelineStatus: "complete"`, `error: null`)

## Execution Log (10/10 Completed)
| # | Fixture File | Status | HTTP | Pipeline | Notes |
|---|---|---|---|---|---|
| 01 | `01-egypt-juice-fmcg.json` | DONE | 200 | `complete` | Passed |
| 02 | `02-egypt-restaurant.json` | DONE | 200 | `complete` | Passed on exact filename (`02-egypt-restaurant.json`) |
| 03 | `03-egypt-education.json` | DONE | 200 | `complete` | Passed |
| 04 | `04-egypt-culture-tourism.json` | DONE | 200 | `complete` | Passed on single-brief retry after initial non-JSON parser error in Creative debate |
| 05 | `05-gulf-banking.json` | DONE | 200 | `complete` | Passed |
| 06 | `06-gulf-real-estate.json` | DONE | 200 | `complete` | Passed on single-brief run after cooldown (first batch hit `HTTP 429`) |
| 07 | `07-gulf-food-delivery.json` | DONE | 200 | `complete` | Passed in 65s-paced sequential tail run |
| 08 | `08-english-public-transit.json` | DONE | 200 | `complete` | Passed in 65s-paced sequential tail run |
| 09 | `09-english-outdoor-apparel.json` | DONE | 200 | `complete` | Passed in 65s-paced sequential tail run |
| 10 | `10-english-community-food-network.json` | DONE | 200 | `complete` | Passed in 65s-paced sequential tail run |

## Key Operational Takeaways
1. **Rate-limit pacing matters:** Multi-stage `/api/full-pipeline` runs make several internal model calls per brief; short gaps (4s) triggered `HTTP 429` / `502` cooldowns on `06–10`, while a **65-second interval** cleared `07–10` cleanly with zero retries needed.
2. **Occasional JSON format variance:** Brief `04` hit a transient non-JSON output in `Creative debate` and succeeded immediately on retry.
3. **Clean lifecycle:** Stopping the background `node dist/index.js` process after runs kept port `3217` and memory clean.
