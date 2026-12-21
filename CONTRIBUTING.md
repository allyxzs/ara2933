# Contributing to ARA 2933 — Everyday Guide · Rest

Thank you for helping the Everyday Guide pace days around rest. The project is deliberately small: one `index.html`, trilingual docs, no build step.

## Ground rules
- **Local-first, always.** No accounts, analytics, or network calls for user data. Schedules, anchors, and energy notes live only in browser local storage.
- **Trilingual parity (EN/PT/ES).** Every string, README section, guide paragraph, and scenario summary ships in English, Portuguese, and Spanish in the same change.
- **Rest is scheduled, not earned.** Breaks, pauses, and early closes are first-class features. Nothing here should gamify productivity or punish a low-energy day.
- **No dependencies.** Plain HTML/CSS/JS in `index.html`; Node standard library only in tests.

## Before you commit
1. Open `index.html`, plan a sample day in all three languages, keyboard only, reduced motion on.
2. Run the tests:

   ```bash
   node tests/run.mjs
   ```

   They check required files, EN/PT/ES parity markers, and local-first guarantees; CI runs the same command on push and pull requests.
3. Update `CHANGELOG.md` (Unreleased) and mirror doc changes in `README.md`, `README.pt-BR.md`, and `README.es.md`.

## Style
Small focused commits, imperative messages ("Add midday pause anchor"). Calm defaults, generous spacing, language that helps at 3 p.m. Labels, focus states, and contrast stay intact.

## Português (resumo)
Mantenha o projeto local-first, a paridade EN/PT/ES e o descanso agendado, não merecido. Teste `index.html` nos três idiomas e rode `node tests/run.mjs` antes do commit.

## Español (resumen)
Mantén el proyecto local-first, la paridad EN/PT/ES y el descanso programado, no merecido. Prueba `index.html` en los tres idiomas y ejecuta `node tests/run.mjs` antes del commit.
