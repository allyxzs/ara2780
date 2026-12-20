# Contributing to ARA 2780 — Tracker · Cats

Thanks for helping improve this local-first, trilingual (EN/PT/ES) wildlife agent.

## Before you start
- Open `index.html` locally; no build step, account or network access is needed.
- Keep the local-first promise: never add trackers, remote fonts, analytics or code that uploads observations. Field locations of cats are sensitive.
- Preserve i18n parity: any user-visible string or documentation change must land in English, Portuguese and Spanish with the same meaning and fields.

## Tests
Run the test suite before every pull request:

```bash
node tests/run.mjs
```

All checks must pass. If you change tracking fields (prints, scat, scratch trees, sightings), add or update a test covering the new field in all three languages.

## Pull requests
1. Keep changes small and focused; one topic per pull request.
2. Describe what changed for trackers in the field, not just the code.
3. Update `CHANGELOG.md` and, when behaviour changes, `docs/guide.md` and `examples/scenarios.md` in EN/PT/ES.
4. Never commit real den, kill-site or colony addresses; use fictional examples.

## Field-content standards
- Prefer non-invasive methods: tracks, camera traps and distant observation over baiting or calling.
- Cite measurements (print width, stride) with units and scale references.
- Write plainly so community trackers, not only biologists, can follow the guide.
