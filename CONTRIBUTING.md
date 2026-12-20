# Contributing to ARA 2604 · Landscape Guide · Mountains

Thank you for helping people read mountain landscapes as stories — landform, water, vegetation, and human settlement together.

## Ways to contribute

- Improve the landscape interpretation guidance, altitude bands, or profile explorer.
- Sharpen the trilingual documentation (`README.md`, `README.pt-BR.md`, `README.es.md`, `docs/guide.md`).
- Add realistic usage scenarios in `examples/scenarios.md`.
- Fix accessibility, responsiveness, or local-data handling in `index.html`.

## Before you open a pull request

1. Keep changes focused: one improvement per pull request, with a clear description.
2. Run the test suite and make sure it passes:

   ```bash
   node tests/run.mjs
   ```

3. Open `index.html` in a browser and check the page in all three languages.
4. Update the changelog when behaviour or content changes.

## Trilingual parity (EN/PT/ES)

Every user-facing string must exist in English, Portuguese, and Spanish with the same meaning. Never add or change text in one language only. Landscape terms (valley, terrace, tree line) deserve the same care in each language — check that PT and ES use the terms a local guide would actually say.

## Local-first principles

- No accounts, no tracking, no network calls for user data.
- Notes and preferences stay in the browser's local storage on the user's device.
- The page must keep working offline once loaded.
- Never add a feature that sends personal observations to a server.

## Honest limits

The agent teaches landscape reading; it holds no data about real places, trails, rules, or ownership. Contributions must preserve that honesty and never present generic interpretation as authoritative guidance for a specific location.
