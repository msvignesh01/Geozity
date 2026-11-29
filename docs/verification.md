# Verification context

Current work covers H1, H2, H3, and ElevenLabs reply-voice selection on `main`. The Cloudflare Worker (`geozity-api`, version `a69e010e-1bc2-4376-a17e-8b0d9c076c4d`) and Vercel frontend (`geozity-globe`) are deployed from the root repository on `main`. Live Worker deployments use `pnpm run deploy:api` separately from website source pushes.

Previously recorded checks in this repository: 66 unit/integration tests, typecheck, formatting, and build passed after the Wikipedia enrichment correction. An earlier checkpoint recorded 16 controlled desktop/mobile browser cases; three fresh-connection live rehearsals recorded 30/30 search checks; both voice providers passed synthesized-audio/transcription checks. A subsequent live Bengaluru park search included Cubbon Park's Wikipedia summary. These are dated results, not claims that all live checks were rerun during repository cleanup.

Local evidence artifacts live in ignored `.deployment/release-verification.json` and `.deployment/version-1-hackathon-checkpoint.json` on the developer machine; they are not committed to GitHub.

Pending release gates: physical-phone behavior, first-time human usability, actual human accents/noisy mixed speech, production load, and wider privacy/license acceptance. Controlled mobile viewports and synthetic microphone audio do not resolve those gaps. No full production readiness or full H1/H3 roadmap acceptance is claimed. H4–H6 remain outside this work.

## Earlier checkpoint checks — 16 November 2026

At source commit `f30df9f`, all 66 unit/integration tests, TypeScript, formatting, and the production build passed. All 16 existing controlled browser cases plus two daily-quota recovery cases passed at desktop and 360 px mobile widths using controlled API replies.

A subsequent draft-preservation fix kept submitted text after a failed search and preserved a newer question typed while a previous search was pending, passing 66 unit/integration tests and 20 controlled desktop/mobile browser cases.

## Resumed H2/H3 implementation

The outing planner accepts one batch of confirmed area, occasion, local date/time/timezone, group size, travel mode, budget, and hard/soft requirements. Two to five named provider places form a draft. A separate Geoapify routing adapter supplies leg estimates; simple listed opening windows are checked across the entire visit. Compound/holiday expressions remain unverified. Unknown prices cannot satisfy a hard budget; dietary tags cannot establish allergy safety; venue wheelchair tags cannot establish an accessible route.

Drafts and alternatives remain in page memory with session-bound signed evidence expiring after 30 minutes. Replace/remove edits retain unaffected stop identities and provider evidence and recalculate travel/scheduling. No plans, prompts, coordinates, or recordings are written to new storage. Existing aggregate usage protection applies.

Voice adds hold/release with pointer or keyboard, the click-start alternative, recording cancellation on page hiding/window blur, editable transcripts in both search and outing flows, shared stop/mute/volume controls, user-controlled globe motion, and ElevenLabs reply-voice choice (`jessica` / `sarah`, tested in `tests/browser/voice-choice.spec.ts`). Initial voice testers must be adults under ElevenLabs and Sarvam terms; no youth eligibility or parental-consent system is implemented.

## Gate summary

| Gate                          | Observed state                                                                                                                                                                              | Remaining evidence                                                                                                                                                       |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| H1 software and recovery      | Implemented; controlled desktop/mobile search, medical, clarification, reset, fallback, timeout, and quota checks pass                                                                       | Exact live manifest remainder, three live stakeholder browser rehearsals, physical phone/network, and 4/5 first-time testers within 60 seconds                           |
| H2 planner and edits          | Implemented; at least 20 constraint/timezone scenarios plus API and browser coverage pass                                                                                                   | Real mode-specific routing quality/latency, actual provider cost per useful plan within an owner-agreed target, and controlled human testing                             |
| H3 voice/personality controls | Implemented; existing providers, hold/click/keyboard recording, voice choice, editable transcripts, cancel/stop/mute/volume, and reduced/user-controlled motion pass controlled checks        | Adult human accent/noise transcription accuracy, physical-phone behavior, and account-specific vendor retention confirmation; any youth release remains a separate review |

## Root layout & live service checks — 29 November 2026

Following cleanup and moving Geozity Globe to the repository root (`c6a1c49`, `8504e86`), verification from the repository root passed all 110 unit/integration tests (8 test files), TypeScript (`tsc --noEmit`), Prettier formatting check, Vite production build, and `wrangler deploy --config wrangler.toml --dry-run` (570.97 KiB / 131.72 KiB gzip). After uploading Worker secrets and deploying `geozity-api` (`a69e010e-1bc2-4376-a17e-8b0d9c076c4d`), live checks on `https://geozity-globe.vercel.app` passed `/api/health` (`200`, `aiMode: "configured"`), `/api/config` (`200`, `elevenlabs` and `sarvam` enabled), `POST /api/location/search` (`Parks in Bengaluru` → `200 ready`, 10 places with Wikipedia summary), and `POST /api/outing/create` contract check (`400 INVALID_INPUT` instead of `404`). See [developer setup](developer-setup.md) for repeatable and opt-in live commands.
