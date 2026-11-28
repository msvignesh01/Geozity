# Project structure

This repository contains the **Geozity Globe** application (`globe/`) along with its configuration templates and documentation.

| Path                                             | Responsibility                                                                                  |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| globe/src/App.tsx                                | Search/outing mode, state, cancellation, location, voice selection, and speech/motion controls  |
| globe/src/components/Globe.tsx                   | MapLibre globe, markers, selection, and map fallback                                            |
| globe/src/components/Voice.tsx                   | Consent, recording, cancellation, and transcript review                                         |
| globe/src/components/OutingPlanner.tsx           | Confirmed outing form, reviewable description/transcript, drafts, and targeted edits            |
| globe/src/domain/outing.ts                       | Outing schemas, hard/preference evidence rules, local-time conversion, and opening-window checks |
| globe/src/server/outing.ts                       | Bounded candidate selection, session-bound signed drafts, and edit orchestration                |
| globe/src/server/routes.ts                       | Separate mode-specific Geoapify routing adapter and honest unverified legs                      |
| globe/src/domain/                                | Validated search/response contracts, categories, intent rules, and voice model defaults         |
| globe/src/server/app.ts                          | Hono API routes and request/session boundaries                                                  |
| globe/src/server/maps.ts                         | Geoapify search, result normalization/ranking, and article enrichment                           |
| globe/src/server/security.ts                     | Signed anonymous sessions and search context                                                    |
| globe/src/server/budget.ts                       | Fail-closed Supabase usage reservations                                                         |
| globe/src/server/ai.ts and intent-provider.ts    | Optional direct Sarvam intent interpretation                                                    |
| globe/src/server/voice.ts and voice-providers.ts | Audio validation, allowances, and provider calls                                                |
| globe/worker.ts                                  | Cloudflare Worker API entrypoint                                                                |
| globe/supabase/migrations/                       | Database setup SQL; review before applying to any shared project                                |
| globe/scripts/                                   | Local setting preparation and opt-in live AI/voice checks                                       |
| globe/tests/                                     | Unit/integration, controlled browser, and separate live tests                                   |
| globe/vercel.json                                | Hosted website API forwarding and security headers                                              |
| globe/wrangler.toml                              | Hosted Worker configuration, account, and non-secret limits                                     |
| globe/wrangler.local.toml                        | Local website/Worker configuration                                                              |
| .env.example                                     | Root setup template read by `globe/tests/configuration.test.ts`                                 |
| readme-assets/                                   | Version 2 interface screenshots                                                                 |
| docs/                                            | User, engineering, and operating references                                                     |
| PRODUCT_PROGRESSION.md                           | Interface screenshot gallery                                                                    |
| .deployment/                                     | Ignored local deployment/evidence files; not shipped                                            |

The repository has no root `package.json`; run `pnpm` commands inside `globe/`. `.env.local`, `globe/.dev.vars`, dependency directories, build/test outputs, and local verification files remain ignored under `.gitignore`.

The outing planner is connected in `globe/`, including `/api/outing/create` and `/api/outing/edit`. Current tests include search/provider/budget/voice regressions, voice-choice browser coverage, outing scenarios, signed-edit/expiry cases, and routing contracts. Outing and voice-choice API changes require a matching Worker release alongside website builds.
