# QuizReady Packs

The website and curated study-pack catalog for QuizReady. The app source and
private study vault live elsewhere; this repository contains only the website
and packs explicitly approved for redistribution. Large neutral libraries are
distributed as GitHub Release assets and are not committed to Git history.

## Run

```sh
npm ci
npm run dev
```

## Build

```sh
npm run build
```

The production site is written to `dist`. Pushes to `main` build and deploy it
through GitHub Pages at https://sjosidan.github.io/quizready-packs/.

## Pack Studio

- Imports legacy SQLite Anki `.apkg` files, Anki text exports, CSV, TSV, and
  existing `.quizpack` files.
- Converts basic, cloze, and template-generated cards with embedded images and
  pronunciation audio. Scheduling, video, LaTeX, and notetype-specific
  interactive layouts are not preserved.
- Creates manual cards with optional answer explanations.
- Saves My packs in browser local storage and downloads validated `.quizpack` JSON.
- Does not upload deck contents to a server.

Modern compressed Anki collections that cannot be read should be exported from
Anki as text. Review card content and redistribution rights before publishing.

## Publish a curated pack

For a small JSON study pack, use the app repository's `tools/publish_pack.py`
command, or add the validated `.quizpack` to `public/packs/` and update
`public/catalog.json`. The full neutral library is a ZIP content pack released
as a GitHub Release asset; mark it with `"downloadMode": "direct"` in the
catalog. Record its size and SHA-256 in the catalog after archive verification.
Public multi-user uploads need a separate authenticated, moderated backend.
