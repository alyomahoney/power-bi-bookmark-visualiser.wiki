# Known Issues and Roadmap

Status at commit `bb697de`. "Confirmed" means it was reproduced or checked directly; "From code" means it follows from reading the source and has not been reproduced in the UI.

## Fix first

| Issue | Evidence | Where and suggested fix |
|---|---|---|
| **Drag-and-drop of a folder fails** with "definition/version.json not found" | Confirmed in headless Chrome with an emulated folder drop; the folder picker works with the same folder | `UploadZone.tsx` passes `dataTransfer.files`, which holds the folder itself, not its contents. Walk the `FileSystemEntry` tree (`webkitGetAsEntry`, `createReader().readEntries` in a loop) and supply relative paths, since dropped files have no `webkitRelativePath` |
| **Canvas fades visuals that the bookmark would not hide** | From code; the sample report has 2 bookmarks that suppress Display yet record hidden visuals, and 11 "Selected visuals" bookmarks recording hidden visuals outside their targets | `WireframeCanvas.tsx` uses `hiddenVisualIds` regardless of `options`. Apply fading only if the type has `display`, and for selected scope only to targets |
| **Lint fails** (24 errors, 3 warnings on a clean clone) | Confirmed | Mostly `react-refresh/only-export-components` and `react-hooks/set-state-in-effect`; also unused variables in the Motion mock. A local `coverage/` folder adds warnings because ESLint only ignores `dist` |

## Behaviour gaps

| Issue | Evidence |
|---|---|
| "All visuals" bookmarks get no ring or glow, never match the Visual filter, and the detail panel says "No visuals affected" | From code (`affectedVisualIds` is empty for them) |
| Deselecting a bookmark does not return to the previous page | From code |
| If a bookmark targets a page that failed to parse, no tab is active while the canvas shows the first page | From code |
| `activePageId` is not checked against the parsed pages | From code |
| Pages and visuals that fail to parse are dropped without a warning | From code |
| Demo and real uploads share `auditStore`: after visiting `/demo`, going back to `/audit` can show demo data without the Demo badge; selection and filters can carry across | From code |
| Grouped visuals (`visualGroup` containers) are not handled: group containers would appear as "Unknown Visual" and child positions are not offset by the group | From code; not tried with a grouped report |
| Bookmark groups and their names are discarded | From code |
| Detail panel shows raw visual IDs and does not show the navigation target | From code |
| No filter to isolate `NONE` bookmarks | From code |

## Limits and housekeeping

- Only schema `2.0.0`; no ZIP or `.pbix` (`zipExtractor.ts` is a stub)
- The large-file warning looks only at the **first** file of the folder, so it rarely means anything
- `sessionCache.write` fails silently on quota errors, and the cache has no version
- `FILE_TOO_LARGE` is declared but unused
- `SCHEMA_SUPPORT_URL` is a placeholder pointing at the issues list (see its TODO)
- `pbibookmark.app` URLs do not resolve (see [Deployment](Deployment-Security-and-Privacy))
- The committed `package-lock.json` still lists Geist font packages that `package.json` no longer declares; `npm install` rewrites it
- One JS chunk over 500 kB; the demo data is bundled into it
- `AuditPage` and `DemoPage` are largely duplicated
- `CONTRIBUTING.md` refers to `_bmad-output/project-context.md`, which is not in the repo, and its clone path says `pbi-bookmark-app` instead of the repo name
- No safe-area handling for notched mobile devices; the layout is desktop-oriented (fixed 220 px sidebar)

## Roadmap (V2, not started)

`CONTRIBUTING.md` says contributions for these are not being accepted yet.

- Health scorecard: orphaned, useless and duplicate bookmarks
- Persona archetypes
- Export (PDF, Markdown, docx)
- More demo reports

Other deferred ideas: show the filter pane on the canvas, end-to-end tests with Playwright, a CI pipeline.
