# Contributing and scope

The deployed target is the Version 1 hackathon app using the globe, live search, place details, and optional voice. H2 outing planning and H3 voice/motion controls are maintained in `globe/` on `main`; release checks are still pending. H4–H6 are outside the current work.

Inspect the repository and relevant dependent areas before changes. Reuse the current contracts, provider adapters, and budget checks. Do not add dependencies, unrelated architecture changes, or new product scope without explicit approval.

Get informed approval before deleting features/files, changing stored data or database structure, altering sign-in/permissions, moving domains, changing hosting configuration, publishing to shared environments, or rewriting saved history.

Run the existing checks in `globe/` for behavior changes: `pnpm test`, `pnpm typecheck`, `pnpm format:check`, `pnpm build`, and `pnpm test:browser`. The browser suite uses two workers to bound software-WebGL/audio contention. Tests must prove behavior; controlled browser fixtures do not prove live integration. Live AI/voice checks consume credits and require intentional opt-in. Physical-device and human acceptance are separate evidence.

Write honest docs with working relative links, real script names, and accurate UI labels. Never include credentials, raw user audio, private locations, or management tokens in docs/screenshots/source. Keep `.env.local`, `globe/.dev.vars`, and `.deployment/` ignored.

Keep each change narrow and reversible. Report what was actually checked, its date, and material gaps. Do not call the full roadmap complete on the strength of a passing build.
