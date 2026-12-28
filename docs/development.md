# Development

How to run, test and build Ignite. What it does and how to install it is in the [README](../README.md).

## Run locally

```bash
npm install
npm run dev
```

| Command | What it does |
|---------|--------------|
| `npm run dev` | Starts the dev server |
| `npm run test:run` | Runs the tests once (`npm test` for watch mode) |
| `npm run build` | Builds for production into `dist/` |
| `npm run preview` | Serves the production build |
| `npm run check` | Biome lint and format check |
| `npm run format` | Formats the files in place |
| `npm run gen:icons` | Regenerates the app icons |
| `npm run gen:preview` | Regenerates the README screenshot from invented demo tasks. It drives Brave; set `BRAVE_BIN` to use another Chromium |

## How it is built

Strict MVC with a `subscribe/notify` pattern, in vanilla JavaScript with no framework.

- `src/model/`: tasks, areas, sections, settings and recurrence, on a hand-rolled IndexedDB wrapper.
- `src/views/`: one file per part of the interface.
- `src/controller.js`: connects the two.
- `src/utils/`: small helpers for time, theme, text and keyboard menus.
- `public/`: the web app manifest and the hand-rolled service worker.
- `design-system/`: shared styling, read-only here.
- `tests/`: Vitest, with fake-indexeddb for the storage tests.

Design specs and implementation plans live in [`docs/superpowers/`](superpowers/).

## Deployment

Every push to `main` runs the tests, builds the app and deploys it to GitHub Pages through GitHub Actions. [Ward](https://github.com/malinfossum/ward) runs the checks on every pull request.
