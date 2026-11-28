# Geozity documentation

Updated against the Version 2 Globe source in `globe/` on `main`. Hosting observations below are dated separately from local tests.

The deployed checkpoint is Version 1 for the hackathon. This branch implements H1 fixes, H2 outing drafts, and H3 voice/motion controls (including ElevenLabs Jessica/Sarah reply-voice choice). It is not a full production release or a claim that all live/human acceptance gates have passed. H4–H6 remain outside this work.

- [User guide](user-guide.md): search, location, voice, and limitations.
- [Developer setup](developer-setup.md): local startup, credentials, and test commands.
- [Architecture](architecture.md): Vercel, Cloudflare, Supabase, and providers.
- [Project structure](project-structure.md): `globe/` application and supporting folders.
- [Configuration](configuration.md): server settings, credentials, and recorded models.
- [API reference](api-reference.md): HTTP endpoint contracts and failure semantics.
- [Operations runbook](operations-runbook.md): Vercel, Cloudflare Worker, and recovery steps.
- [Contributing](contributing.md): scope, consent, and validation.
- [Interface gallery](../PRODUCT_PROGRESSION.md): verified Version 2 interface screenshots.
- [Verification record](verification.md): dated evidence and pending live/human/device checks.

The initial globe source was merged into `main` in `90c3c42`, followed by H1–H3 and voice-choice updates (`686bf3e`, `dd34747`). Publishing source updates Vercel's website build when `main` changes; it does not deploy the separately hosted Cloudflare Worker. See [README](../README.md).
