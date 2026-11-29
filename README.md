# Geozity

Ask for nearby hospitals, parks, cafes, restaurants, pharmacies, museums, attractions, libraries, or supermarkets. Geozity resolves a named area or an optional device location, searches live Geoapify/OpenStreetMap records, and displays matching numbered pins and place cards on an interactive 3D MapLibre globe. Follow-up questions can reuse the search area, and optional Sarvam or ElevenLabs voice supports spoken questions and English answers. Distances are approximate straight-line distances, not travel times. Addresses and hours are community-supplied and may be missing or outdated.

## Geozity product overview

The deployed application includes the interactive 3D globe, live place search, place details, optional Sarvam/ElevenLabs voice (including Jessica/Sarah selection), and the **Plan an outing** multi-stop draft planner (`geozity-api` Worker `a69e010e`). Pushing website updates to `main` triggers Vercel builds automatically; backend Worker changes are published separately via `pnpm run deploy:api`.

| Geozity cafe search summary with pins | Cafe details and voice controls |
| -------------------------------------- | ------------------------------- |
| ![Geozity cafe results with numbered map markers](readme-assets/v2-1.png) | ![Geozity cafe details, missing-hours notice and voice controls](readme-assets/v2-2.png) |

See [the interface gallery](PRODUCT_PROGRESSION.md) or [open the live preview](https://geozity-globe.vercel.app).

## Application architecture

The repository hosts a React 19 + MapLibre website on Vercel, a Hono + Zod API running as a Cloudflare Worker, Supabase usage protection (`geozity_reserve_usage`), live Geoapify places, optional Wikipedia/Wikidata details, and direct Sarvam/ElevenLabs voice. Voice transcripts are reviewed before search; answers currently use English.

From the repository root, prepare only missing credentials in `.env.local` using `.env.example`, then run:

```powershell
pnpm install --frozen-lockfile
pnpm dev
```

Open `http://127.0.0.1:8780/`. Supabase's usage function must already be initialized in the intended project. Local use consumes real provider and database capacity. AI and voice default off in sample configurations; keys alone do not enable them. See [setup](docs/developer-setup.md) and [configuration](docs/configuration.md).

From the repository root, repeatable checks are `pnpm test`, `pnpm typecheck`, `pnpm format:check`, and `pnpm build`. Live checks (`pnpm test:live`, `pnpm test:ai:live`, `pnpm test:voice:live`) are separate and consume provider capacity. [Verification](docs/verification.md) records verified checks alongside pending physical-device and human-voice acceptance gates.

### Hosting summary

| Vercel project  | Root directory | Website                                           | Server     |
| --------------- | -------------- | ------------------------------------------------- | ---------- |
| `geozity-globe` | `.` (repo root)| [Geozity Globe](https://geozity-globe.vercel.app) | Cloudflare |

See the [documentation index](docs/index.md), [user guide](docs/user-guide.md), [API reference](docs/api-reference.md), and [operations runbook](docs/operations-runbook.md).
