# Known Issues and Roadmap

Status on 14 December 2026. "From code" means it follows from reading the source and has not been reproduced in the UI.

## Recently fixed (14 December 2026)

| Was | Fix |
|---|---|
| Dragging a report folder failed with "definition/version.json not found" | `readDroppedFolder` reads the folder contents |
| The canvas faded visuals a bookmark would not hide | `getHiddenByBookmark` applies the bookmark's options |
| `npm run lint` failed | Fixed; lint is clean |
| Social preview, sitemap and robots pointed at a domain that did not resolve | They now use the Vercel URL |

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

- Drag-and-drop has only been verified in Chrome

- Only schema `2.0.0`; no ZIP or `.pbix` (`zipExtractor.ts` is a stub)
- The large-file warning looks only at the **first** file of the folder, so it rarely means anything
- `sessionCache.write` fails silently on quota errors, and the cache has no version
- `FILE_TOO_LARGE` is declared but unused
- `SCHEMA_SUPPORT_URL` is a placeholder pointing at the issues list (see its TODO)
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
