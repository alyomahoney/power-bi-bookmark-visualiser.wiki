# Getting Started

## Requirements

- **Node.js**: the repo does not pin a version (no `engines` field, no `.nvmrc`). Vite 8 needs Node 20.19+ or 22.12+. The figures in this wiki were produced with Node 25.9.0 and npm 11.12.1.
- **A Chromium, Firefox or Safari browser.** The app blocks old versions, see [UI and Features](UI-and-Features#browser-gate).
- **A PBIR report** to test with. Power BI Desktop produces one when you save as a Power BI Project (PBIP) with the PBIR report format enabled.

## Install and run

```bash
git clone https://github.com/alyomahoney/power-bi-bookmark-visualiser.git
cd power-bi-bookmark-visualiser/app
npm install
npm run dev
```

Open http://localhost:5173. The quickest smoke test is http://localhost:5173/demo, which needs no file.

## Commands (all from `app/`)

| Command | What it does | State at `bb697de` |
|---|---|---|
| `npm run dev` | Vite dev server on port 5173 | works |
| `npm run build` | `tsc -b && vite build` into `app/dist/` | type check and Vite build pass; Vite warns the JS chunk is over 500 kB (about 611 kB, 187 kB gzipped) |
| `npm run preview` | Serves the production build locally | |
| `npm test` | Vitest in watch mode | |
| `npm test -- --run` | Single run | 712 pass |
| `npm run test:coverage` | Single run with V8 coverage | 90% statements, 84% branches |
| `npm run lint` | ESLint 9 flat config | **fails**, see [Known Issues](Known-Issues-and-Roadmap) |

The README suggests `npm test -- --pool=vmForks --run`. The default pool also passes.

## Environment variables

Copy `app/.env.example` to `app/.env.local` only if you need it.

| Variable | Purpose |
|---|---|
| `VITE_PLAUSIBLE_DOMAIN` | Plausible site domain (no `https://`). Empty or absent means **no analytics script is loaded**, which is what you want locally. |

It is read at build time, so changing it needs a rebuild.

## Loading a report

1. Click the upload zone (**do not drag and drop**, it is broken).
2. Pick the `MyReport.Report` folder, or the PBIP project folder that contains it. Pick a project with a single report: files are matched by path suffix, so two reports in one folder would be mixed together.
3. The browser may ask you to confirm uploading a folder. Nothing leaves your machine.

You land on `/audit`. A refresh restores the report from `sessionStorage`; closing the tab discards it.

## The sample report

The original author tests against `sales_report_for_bookmarks.Report/` at the repo root. It is **git-ignored**, so a fresh clone does not have it: ask for a copy. It has 8 pages and 57 bookmarks built to cover bookmark property combinations, many visual types, toggle pairs, orphans, duplicates and poorly named bookmarks. Parsed by this app it gives 57 bookmarks, 3 toggle pairs and no parse warnings.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| "definition/version.json not found" | You dragged the folder (broken), or picked the wrong folder |
| "Unsupported Schema Version" | `definition/version.json` is not version `2.0.0` |
| "Some bookmarks could not be fully parsed" | A bookmark file is missing, malformed or duplicated. The app does not say which one; inspect `parseWarnings` in the `pbi-bookmark-audit` session storage entry |
| Old or odd data after pulling changes | Clear `sessionStorage`; the cache is not versioned |
| A visual shows as "Unknown Visual" | Its type is not registered. See [Common Tasks](Common-Tasks) |
