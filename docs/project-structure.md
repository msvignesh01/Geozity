# Project structure

This repository contains the **Geozity Globe** application directly at the repository root along with its configuration templates and documentation.

| Path                                       | Responsibility                                                                                  |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| src/App.tsx                                | Search/outing mode, state, cancellation, location, voice selection, and speech/motion controls  |
| src/components/Globe.tsx                   | MapLibre globe, markers, selection, and map fallback                                            |
| src/components/Voice.tsx                   | Consent, recording, cancellation, and transcript review                                         |
| src/components/OutingPlanner.tsx           | Confirmed outing form, reviewable description/transcript, drafts, and targeted edits            |
| src/domain/outing.ts                       | Outing schemas, hard/preference evidence rules, local-time conversion, and opening-window checks |
| src/server/outing.ts                       | Bounded candidate selection, session-bound signed drafts, and edit orchestration                |
| src/server/routes.ts                       | Separate mode-specific Geoapify routing adapter and honest unverified legs                      |
| src/domain/                                | Validated search/response contracts, categories, intent rules, and voice model defaults         |
| src/server/app.ts                          | Hono API routes and request/session boundaries                                                  |
| src/server/maps.ts                         | Geoapify search, result normalization/ranking, and article enrichment                           |
| src/server/security.ts                     | Signed anonymous sessions and search context                                                    |
| src/server/budget.ts                       | Fail-closed Supabase usage reservations                                                         |
| src/server/ai.ts and intent-provider.ts    | Optional direct Sarvam intent interpretation                                                    |
| src/server/voice.ts and voice-providers.ts | Audio validation, allowances, and provider calls                                                |
| worker.ts                                  | Cloudflare Worker API entrypoint                                                                |
| supabase/migrations/                       | Database setup SQL; review before applying to any shared project                                |
| scripts/                                   | Local setting preparation and opt-in live AI/voice checks                                       |
| tests/                                     | Unit/integration, controlled browser, and separate live tests                                   |
| vercel.json                                | Hosted website API forwarding and security headers                                              |
| wrangler.toml                              | Hosted Worker configuration, account, and non-secret limits                                     |
| wrangler.local.toml                        | Local website/Worker configuration                                                              |
| .env.example                               | Root setup template read by `tests/configuration.test.ts`                                       |
| readme-assets/                             | Version 2 interface screenshots                                                                 |
| docs/                                      | User, engineering, and operating references                                                     |
| PRODUCT_PROGRESSION.md                     | Interface screenshot gallery                                                                    |
| .deployment/                               | Ignored local deployment/evidence files; not shipped                                            |

Run `pnpm` commands directly from the repository root. `.env.local`, `.dev.vars`, dependency directories, build/test outputs, and local verification files remain ignored under `.gitignore`.

The outing planner is connected on `main`, including `/api/outing/create` and `/api/outing/edit`. Current tests include search/provider/budget/voice regressions, voice-choice browser coverage, outing scenarios, signed-edit/expiry cases, and routing contracts. Outing and voice-choice API changes require a matching Worker release alongside website builds.
