# Contributing to ARA 3010 — Dreamer · Fairies

Thank you for helping the Dreamer grow. This is a local-first, trilingual (EN/PT/ES) dreams & fantasy agent: a single `index.html`, documentation in `docs/`, examples in `examples/`, and tests in `tests/run.mjs`. There is no build step and no backend.

## Before you start
- Open `index.html` in a browser (or serve the folder with any static server) and try the Dreamer in all three languages.
- Read `docs/guide.md` and `examples/scenarios.md` so new dream prompts, symbols and fairy motifs match the role: gentle dream capture, weaving and reflection — never fortune-telling or medical advice.

## Tests
Run the test suite before and after every change:

```bash
node tests/run.mjs
```

CI runs the same command on every push and pull request (`.github/workflows/ci.yml`, Node 20). A change is ready only when the tests pass locally and in CI.

## i18n parity (EN/PT/ES)
- Every user-visible string must exist in English, Portuguese and Spanish with the same keys and the same meaning; do not add a string in one language only.
- Keep `README.md`, `README.pt-BR.md` and `README.es.md` in sync: same sections, same order, equivalent detail.
- Fairy names, mood labels and closing questions need natural translations, not word-for-word calques; note any idiom you adapt in your pull request.

## Local-first principles
- No accounts, no analytics, no network calls for core features; saved dreams stay in browser storage on the user's device.
- Do not add trackers, remote fonts that block rendering, or dependencies that require a build step.
- Export/copy features must be explicit user actions; never send dream text anywhere automatically.

## Pull requests
- Keep each pull request focused: one feature, fix or translation pass.
- Describe what changed, how you tested it (`node tests/run.mjs` output), and which languages you touched.
- Update `CHANGELOG.md` and, when behaviour changes, `docs/guide.md` plus `examples/scenarios.md`.
