# Parsing Pipeline

Code: [`app/src/workers/`](https://github.com/alyomahoney/power-bi-bookmark-visualiser/tree/main/app/src/workers)

## Main thread: `useParserWorker`

`startParsing(files)` terminates any running worker, creates a new one, and posts the files with their `webkitRelativePath`.

On `SUCCESS` it: records the `file_uploaded` event, clears errors, derives the report name from the top folder name, writes the session cache, sets `auditStore`, and navigates to `/audit`. Messages from a superseded worker are ignored.

`cancelParsing()` terminates the worker. It is called when `UploadPage` unmounts.

## Protocol (`types/worker.ts`)

| Direction | Message |
|---|---|
| in | `PARSE_FILE { files, relativePaths }` |
| in | `CANCEL` (the worker ignores it; `terminate()` does the work) |
| out | `PROGRESS { step: 'reading' \| 'parsing' \| 'building' \| 'complete' }` |
| out | `SUCCESS { payload: AuditReport }` |
| out | `ERROR { error: { code, message, detectedVersion? } }` |

`assertNever` makes an unhandled message type a compile error.

## Stages (`pbir.worker.ts`)

```mermaid
flowchart TD
  A[reading] --> B["extractIfArchive (pass-through stub)"]
  B --> C[detectSchemaVersion]
  C -->|fails| X[ERROR]
  C --> D[parsing: parseBookmarks]
  D --> E[detectTogglePairs]
  E --> F[building: parsePages]
  F --> G[SUCCESS]
```

Files are always located by **path suffix or pattern**, never by bare file name.

### 1. `zipExtractor.ts`

Returns its input unchanged. It is the placeholder for future ZIP / `.pbix` support.

### 2. `schemaDetector.ts`

Reads `definition/version.json`. The `version` string must be in `SUPPORTED_SCHEMA_VERSIONS` (`constants/schemas.ts`, currently only `"2.0.0"`).

- Wrong version → `SchemaDetectionError` → `UNSUPPORTED_SCHEMA_VERSION`
- File missing or no string `version` → `MALFORMED_FILE`

### 3. `bookmarkParser.ts`

1. Read `bookmarks/bookmarks.json`. Missing or invalid gives zero bookmarks plus a warning, not an error.
2. Flatten `items`: a group (has `children` and `displayName`) contributes its children; an item without `children` is an ungrouped bookmark. **Group names and grouping are discarded.**
3. De-duplicate IDs (with a warning).
4. For each `{id}.bookmark.json`, require string `name` and `displayName`, else warn and skip.
5. Derive fields:

| Field | Rule |
|---|---|
| `id` / `name` | from `name` / `displayName` |
| `targetPageId` | `explorationState.activeSection`, unless `suppressActiveSection` is true |
| `affectedVisualIds` | `options.targetVisualNames` if `applyOnlyToTargetVisuals`, else empty (if the flag is set with no list: empty plus warning) |
| `hiddenVisualIds` | every visual in any section with `singleVisual.display.mode === "hidden"` |
| `type` | see below |
| `filterState` | the whole `explorationState` object, despite the name |

A single bad bookmark never fails the whole parse.

### 4. `bookmarkClassifier.ts`

```
hasData    = options.suppressData !== true
hasDisplay = options.suppressDisplay !== true
hasPage    = targetPageId !== undefined
```

The eight `BookmarkType` values are the combinations of those three. Use `typeHasAxis(type, axis)` from `shared/utils/bookmarkType.ts` to test one, rather than comparing strings.

### 5. `togglePairDetector.ts`

Power BI has no "toggle" concept, so this is a heuristic.

**Candidates** must satisfy all of: `applyOnlyToTargetVisuals`, `suppressData`, `suppressActiveSection`, and at least one target visual.

Candidates are grouped by their **exact set** of target visual IDs. Then:

- 2 members → a **pair**, only if every target visual has opposite visibility in the two
- 3 or more → a **set**, if at least one target visual differs between members
- otherwise, nothing

Group id: `toggle-{sorted bookmark ids joined by -}`.

It will miss toggles built from "All visuals" bookmarks, or from bookmarks whose target lists differ.

### 6. `wireframeLayoutParser.ts`

1. Read `pages/pages.json` for `pageOrder` and `activePageName`.
2. Index `*/page.json` and `*/visuals/*/visual.json` by page folder name.
3. Per page: dimensions default to 1280×720 (minimum 1); visuals with `isHidden: true` are dropped; visuals are sorted by `tabOrder` (missing goes last); a missing type becomes `"unknown"`.

It never throws. A broken visual or page is **silently skipped**, with no warning. No `pages.json` gives no pages, and the UI falls back to a detail-only view.

## Errors shown to the user

| Code | Component | Source |
|---|---|---|
| `UNSUPPORTED_SCHEMA_VERSION` | `SchemaErrorMessage` | schema detector |
| `MALFORMED_FILE` | `MalformedFileError` (shows the raw message) | any other pipeline or worker error |
| `FILE_TOO_LARGE` | none | declared but never produced |

The large-file dialog is separate: `UploadPage` shows it when the first file is over `MAX_FILE_SIZE_MB` (5).
