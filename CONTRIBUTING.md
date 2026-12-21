# Contributing to ARA 2691 · Meteorologist · Horizons

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent. Facts about refraction, visibility, fronts, inversions and horizon optics, translations, accessibility fixes and documentation are all welcome.

## Ground rules

- **Local-first, always.** No accounts, telemetry, trackers, cloud sync or network calls for core features. Notes, favourites and quiz progress stay in the browser.
- **Trilingual parity (i18n).** Every user-facing string, fact, quiz question and document section must exist in English, Portuguese (pt-BR) and Spanish (es) with the same meaning. Update `README.md`, `README.pt-BR.md` and `README.es.md` together.
- **Single-page spirit.** The agent ships as `index.html` plus docs and tests. No build step, no heavy dependencies: plain HTML, CSS and JavaScript.
- **Weather humility.** State assumptions for horizon and refraction values, and never present this educational agent as an official forecast or warning source.

## Development

```bash
# Run the test suite (Node 20+)
node tests/run.mjs

# Open the agent locally: just open index.html in a browser.
```

Tests check the page, three READMEs, `docs/guide.md`, `examples/scenarios.md`, this file and `docs/banner.svg`, with EN/PT/ES parity. CI (`.github/workflows/ci.yml`) runs the same command on push and pull request; Pages deploys from `main` via `.github/workflows/pages.yml`.

## Making a change

1. Fork and branch descriptively, e.g. `feat/fata-morgana-fact` or `fix/es-visibility-term`.
2. Make the smallest change that solves the problem, keeping EN/PT/ES in sync in the same commit when possible.
3. Run `node tests/run.mjs` and confirm it passes.
4. Open `index.html` and manually check EN, PT and ES: calculator, search, quiz, challenge, favourites and notes.
5. Commit in the imperative ("Add inversion fact in EN/PT/ES") and open a pull request explaining what changed and why, citing sources for scientific claims.

## Content guidelines

- Facts should be specific, verifiable and about weather at the horizon: refraction, mirages, visibility, fronts, cloud layers, inversions.
- Keep numbers and units identical across languages; translations should read naturally.
- Include safety context: official warnings always win over this agent.

## Português (resumo)

Contribuições são bem-vindas mantendo **local-first** (sem contas, telemetria ou rede no núcleo), **paridade trilíngue EN/PT/ES** em cada texto e documento, e testes verdes com `node tests/run.mjs` antes do pull request.

## Español (resumen)

Las contribuciones son bienvenidas manteniendo **local-first** (sin cuentas, telemetría ni red en el núcleo), **paridad trilingüe EN/PT/ES** en cada texto y documento, y pruebas en verde con `node tests/run.mjs` antes del pull request.
