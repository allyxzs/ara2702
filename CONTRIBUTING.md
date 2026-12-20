# Contributing to ARA 2702 — Wildlife Chronicler · Birds

Thank you for helping this local-first, trilingual bird-chronicling agent stay accurate, honest and useful in the field.

## Ways to contribute
- **Correct a fact:** cite a reliable regional field guide or peer-reviewed source, and say which trait (bill, wing, tail, call, habitat, season) changes.
- **Add a fact or question:** keep it observable in the field without handling birds, approaching nests or using playback near breeding birds. Chronicle-friendly additions note seasonality, first/last dates, song timing or behaviour sequences.
- **Improve wording:** clearer identification language, better local bird names, or a correction in any of EN/PT/ES.
- **Report a bug:** browser, language selected, search term or quiz step, what you expected and what happened. Screenshots help; personal chronicle locations do not — never share precise nest or roost sites.

## Run it locally
Open `index.html` in a modern browser. There is no build step, no dependency install and no server.

## Run the tests
```bash
node tests/run.mjs
```
Use Node 20 (as CI does). The test must pass before and after your change; if you add facts or questions, extend the test expectations in the same pull request so counts and language parity stay verified.

## i18n rules: EN/PT/ES parity
- Every user-visible string, field fact and quiz question exists in English, Portuguese and Spanish. No language is a fallback for another.
- Add or change all three versions in the same commit. Keep species names, measurements and dates identical in meaning; adapt idioms and local bird names naturally rather than word-for-word.
- Update `README.md`, `README.pt-BR.md` and `README.es.md` together when behaviour changes, and mirror guide changes across the EN/PT/ES sections of `docs/guide.md`.
- Check that search still finds the fact from vocabulary in each language.

## Local-first principles
- No accounts, no tracking, no analytics, no network calls and no external assets at runtime.
- Preferences live only in `localStorage` under the `ara2702:` namespace; never store precise locations of nests, roosts or sensitive species.
- The page must keep working offline from a single `index.html` and degrade gracefully with JavaScript storage unavailable.
- Honesty over completeness: mark uncertain identification traits as uncertain, and prefer a smaller correct fact set to a larger speculative one.

## Pull requests
Keep each pull request to one topic, describe the field scenario it improves, state how you tested (`node tests/run.mjs` plus manual checks in EN/PT/ES), and note any source used for bird facts. By contributing you agree your work is licensed under the repository's MIT license.
