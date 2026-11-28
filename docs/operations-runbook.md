# Operations runbook

Checked against the signed-in Vercel dashboard (16 November 2026) and repository configuration. The deployed scope is Version 1 for the hackathon, with Jessica/Sarah voice-choice and higher free-use ceilings merged in `dd34747`. H2/H3 outing and expanded motion/voice controls are maintained in `globe/` on `main` and require a matching Cloudflare Worker deployment. See [the verification record](verification.md) for remaining release gates.

## Hosting inventory

| Vercel project | Website                          | Build folder | API destination                       | Purpose                             |
| -------------- | -------------------------------- | ------------ | ------------------------------------- | ----------------------------------- |
| geozity-globe  | https://geozity-globe.vercel.app | globe/       | geozity-api.geozity-globe.workers.dev | Geozity globe, search, and voice UI |

`geozity-globe` runs in Vicky's Workspace (Hobby), signed in as `msvignesh01`, connected to `msvignesh01/Geozity` on `main`, and uses Node 24.

The Cloudflare Worker is `geozity-api` in the Vignesh Cloudflare account pinned in `globe/wrangler.toml`. Its browser-origin setting is `https://geozity-globe.vercel.app`. The website forwards `/api` requests; its direct Worker URL is an API, not a separate website. Any legacy external Vercel/Render projects are outside this cleaned repository and must be managed directly in their dashboards if no longer needed.

## First checks

1. Confirm the user opened `https://geozity-globe.vercel.app`.
2. Open `/api/health` on that website. It reports Cloudflare Workers and Supabase. A healthy response does not test live providers or storage access.
3. On the website, choose **Parks in Bengaluru**. Verify numbered results and pins, select a card, then choose **Start fresh**. If the result is an error, record the exact message and approximate time, without recording private queries, coordinates, or audio.
4. Inspect the `geozity-globe` Vercel deployment and the `geozity-api` Cloudflare Worker logs. Vercel `Ready` confirms website deployment, not end-to-end search health.

## Application error codes

| Symptom/code                           | Interpretation and response                                                                                                                      |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| NOT_CONFIGURED                         | Check required Worker secret names, Supabase URL, and signing-secret length privately. Never print values.                                       |
| BUDGET_UNAVAILABLE                     | Check Supabase availability, server key, and the installed `geozity_reserve_usage` function. Chargeable work stays blocked; do not bypass counters. |
| QUOTA_REACHED / HTTP 429               | Shared or client daily allowance reached; UTC-day reset applies. Do not automatically increase limits or loop retries.                           |
| SEARCH_PAUSED                          | `DISABLE_EXTERNAL_PROVIDERS` is active. Confirm the owner's intent before changing it.                                                           |
| ORIGIN_DENIED                          | Confirm the visitor uses `https://geozity-globe.vercel.app` and the forwarding/`FRONTEND_ORIGIN` settings agree. Do not disable the check.       |
| INVALID_CONTEXT                        | Choose **Start fresh**; old, modified, or cross-session context is rejected.                                                                     |
| Map/provider failure                   | Check Geoapify key/account allowance, network, and provider status. A valid empty result must remain distinct from an outage.                    |
| Missing Wikipedia summary              | Optional enrichment can fail independently. Only tagged place identities are enriched, up to three; never invent a replacement.                  |
| Voice unavailable or allowance reached | Check selected provider, activation, and allowance. Keep typed search available when voice alone fails.                                          |
| VOICE_CONFIGURATION / VOICE_TIMEOUT    | Check account model access or provider availability. Do not silently substitute models or spend more.                                           |
| Map does not render                    | Check WebGL/browser support and OpenFreeMap tile access; the list should remain usable. Use the map retry control.                               |

Recorded daily shared caps in `globe/wrangler.toml`: 3000 map reservation units, 200 AI calls, 3600 voice seconds, and 10000 spoken characters. Routing can reserve several map units per call. These limit app reservations, not all provider-account usage or exact billing credits. Direct verification scripts bypass application reservations and consume credits. Never use them to work around an exhausted app allowance or run them as a retry loop.

Rewriting or pushing `main` triggers the `geozity-globe` Vercel website build, but it does not deploy the separately hosted Cloudflare Worker. `globe/vercel.json` forwards `/api/*` to that Worker. Do not treat a green website build as a matching frontend/backend release. An approved release must deploy the compatible Worker (`pnpm --dir globe run deploy:api`) and verify search, outing edits, origin handling, and voice together.

## Observability and recovery

For local Worker packaging checks, run `pnpm exec wrangler deploy --config wrangler.toml --dry-run --outdir .wrangler/horizons-dry-run` inside `globe/`. The explicit config avoids stale Vite-generated deployment redirection. A successful dry-run checks packaging only and does not prove remote startup or authorize deployment.

Cloudflare observability is enabled. API logs include request ID, method, status, duration, and stable error codes; budget/provider/AI warnings identify fallback or reservation failure. Correlate using request IDs and times. Do not log secret values, questions, precise coordinates, context tokens, or recordings. Never disable storage or substitute fake results to restore apparent success.

For a bad deployment, identify the last known good website and Worker versions first. Reverting a website does not revert the separately hosted Worker, its secrets, or Supabase data. Perform an approved rollback only after checking compatible contracts and origin settings, then repeat search, reset, and optional voice checks. The earlier recorded Worker correction was version `9eb8b380-e3e6-4aaa-ac7a-106de2e18d2d`; verify actual dashboard state before any rollback.

## Remaining acceptance

Physical-phone tests, first-time human usability tests, human accents/noisy mixed-language voice, and production load have not been established by automated checks. Map accuracy and provider availability remain external dependencies. See [the verification record](verification.md).
