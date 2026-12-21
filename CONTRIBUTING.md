# Contributing to ARA 3096 — Storyteller

Help the Storyteller keep every parallel version of the tale coherent.

## Ground rules
- **Local-first, always.** No accounts, trackers, analytics, or network calls. Stories and drafts stay in `localStorage` under `ara3096:` keys; never send user text anywhere.
- **Trilingual parity (EN/PT/ES).** Every interface string, README, guide section, and scenario summary must exist in English, Portuguese, and Spanish with equivalent meaning, updated in the same change.
- **Single page, no build.** Keep `index.html` self-contained; no bundlers or dependencies.
- **Voice and structure.** New prompts should support narrator voice, one impossible rule per world, recurring objects, and parallel-version notes per chapter.

## Before you commit
1. Run `node tests/run.mjs` — all checks must pass.
2. Open `index.html` and switch through EN, PT, and ES, checking for untranslated strings.
3. Confirm saved chapters survive reload and export cleanly.

## Welcome changes
Story seeds, chapter-structure templates, dialogue prompts, accessibility fixes, and translation improvements (all three languages together).

## Português
Mantenha local-first, paridade trilíngue EN/PT/ES e página única sem build. Rode `node tests/run.mjs` antes de enviar e confira os três idiomas.

## Español
Mantén local-first, paridad trilingüe EN/PT/ES y página única sin compilación. Ejecuta `node tests/run.mjs` antes de enviar y revisa los tres idiomas.
