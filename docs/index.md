# Geozity documentation

Updated against the Geozity Globe source on `main`. Hosting observations below are dated separately from local tests.

Geozity Globe (`geozity-globe` on Vercel + `geozity-api` Cloudflare Worker `a69e010e`) delivers live place search, outing drafts, and optional Sarvam/ElevenLabs voice controls (including Jessica/Sarah reply-voice choice). Automated and live endpoint checks are recorded separately from pending physical-device and human-voice acceptance gates. H4–H6 remain outside this work.

- [User guide](user-guide.md): search, location, voice, and limitations.
- [Developer setup](developer-setup.md): local startup, credentials, and test commands.
- [Architecture](architecture.md): Vercel, Cloudflare, Supabase, and providers.
- [Project structure](project-structure.md): repository layout and modules.
- [Configuration](configuration.md): server settings, credentials, and recorded models.
- [API reference](api-reference.md): HTTP endpoint contracts and failure semantics.
- [Operations runbook](operations-runbook.md): Vercel, Cloudflare Worker, and recovery steps.
- [Contributing](contributing.md): scope, consent, and validation.
- [Interface gallery](../PRODUCT_PROGRESSION.md): verified Version 2 interface screenshots.
- [Verification record](verification.md): dated evidence and pending live/human/device checks.

The initial globe source was merged into `main` in `90c3c42`, followed by H1–H3, voice-choice, and root-layout updates (`686bf3e`, `dd34747`, `47289d6`). Publishing source updates Vercel's website build when `main` changes; it does not deploy the separately hosted Cloudflare Worker. See [README](../README.md).
