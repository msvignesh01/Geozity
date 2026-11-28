# Configuration reference

Current Geozity Globe application, checked against `globe/.env.example`, `.env.example`, and `globe/wrangler.toml`. Root `.env.example` explains where to obtain credentials; `globe/.env.example` lists local Worker settings. Samples deliberately default AI/voice off. They are not a dump of hosted secrets or hosted activation state.

## Required server settings

| Name                      | Purpose                                                                   |
| ------------------------- | ------------------------------------------------------------------------- |
| GEOAPIFY_API_KEY          | Live geocoding and place records                                          |
| SUPABASE_URL              | Intended Supabase project URL                                             |
| SUPABASE_SECRET_KEY       | Preferred private server key                                              |
| SUPABASE_SERVICE_ROLE_KEY | Legacy server-key alternative; only one server key is needed              |
| SESSION_HMAC_SECRET       | At least 32 characters; signs anonymous sessions and context              |
| FRONTEND_ORIGIN           | Hosted allowed browser origin; currently https://geozity-globe.vercel.app |
| MAP_STYLE_URL             | MapLibre style; configured OpenFreeMap liberty style                      |

`SUPABASE_ACCESS_TOKEN` is a setup/management credential, not a runtime key. The existing local misspelled name `supbase_acess_key` is a setup-only historical alias; the app does not read it. Do not copy management tokens to Vercel or the Worker. Vercel/Cloudflare management credentials likewise stay out of runtime settings.

## Optional provider settings

`ENABLE_AI=true` needs `SARVAM_API_KEY`, `AI_MODEL`, and a positive `DAILY_AI_CALL_LIMIT`. `ENABLE_VOICE=true` needs the selected provider key and positive voice/speech limits. Merely saving a key does not activate those features in the local sample.

| Setting              | Recorded default in current code |
| -------------------- | -------------------------------- |
| AI_MODEL             | sarvam-105b-conversations        |
| ELEVENLABS_STT_MODEL | scribe_v3                        |
| ELEVENLABS_TTS_MODEL | eleven_v4                        |
| SARVAM_STT_MODEL     | saaras:v4                        |
| SARVAM_TTS_MODEL     | bulbul:v4-flash                  |
| SARVAM_TTS_LANGUAGE  | en-IN                            |

ElevenLabs uses `ELEVENLABS_API_KEY` and optional `ELEVENLABS_VOICE_ID`; absent a voice ID (or when choosing Jessica/Sarah in the UI), code uses the built-in voice mapping (defaulting to Jessica). Sarvam uses `SARVAM_API_KEY` for both voice and optional intent interpretation. Sarvam transcription translates to editable English; changing the speech language setting does not translate answer text. These are configured model names, not a claim that they will remain each provider's latest model. Account access must be checked before changing them.

## Usage limits and pause switch

These daily app ceilings are not renewing provider credits. ElevenLabs is on Free with 10,000 monthly credits and paid overages disabled. Sarvam uses its existing prepaid balance; the owner confirmed auto-recharge is off. Both stop when their account balance is exhausted, even if an app counter still has room. All services sharing a provider account draw on that account. Per-visitor safeguards remain enabled. Cloudflare, Vercel, and Supabase retain their provider-enforced Free-plan limits; no paid plan or top-up was enabled.

Recorded hosted shared daily allowances in `globe/wrangler.toml` are 3000 map units, 200 AI calls, 3600 voice seconds, and 10000 spoken characters. Geocoding and POI requests each reserve one map unit; routing reserves baseline leg units plus two conservative margin units. These app units are not an exact provider bill. Per-client limits also apply. Supabase reservations use UTC days; a failed reservation blocks chargeable work. A provider failure may still consume the reserved allowance. These are app safeguards, not a billing guarantee or substitute for account spending controls.

H2 uses the existing map key, budget meter, and signing secret; it adds no database, account, or provider credential. Draft evidence expires after 30 minutes, with 2–5 stops and a 5 km candidate radius. Opening-hour parsing is deliberately limited to supported simple expressions; complex/holiday expressions stay unverified. Voice volume/mute and globe-motion choices remain in page memory and do not alter vendor settings.

The owner approved adult-only initial voice testers. Keep youth access and vendor retention/account settings under review; do not infer zero vendor retention from Geozity's lack of recording storage. Local AI/voice remain off unless explicitly enabled in existing local settings.

`DISABLE_EXTERNAL_PROVIDERS=true` pauses metered search/voice work; optional AI falls back to rules. Static map tiles are loaded by the browser separately. Limits are `DAILY_MAP_CALL_LIMIT`, `DAILY_AI_CALL_LIMIT`, `DAILY_VOICE_SECONDS_LIMIT`, and `DAILY_SPEECH_CHAR_LIMIT`. Missing/invalid limits fail closed.

## Deployment ownership

Vercel project `geozity-globe` builds from `globe/` in Vicky's Workspace and is linked to `msvignesh01/Geozity`. The Cloudflare Worker account (`geozity-api`) is explicitly pinned in `globe/wrangler.toml`. See [the operations runbook](operations-runbook.md). Local file edits do not update hosted secrets. Never place credentials in `VITE_` variables, documentation, or Git.
