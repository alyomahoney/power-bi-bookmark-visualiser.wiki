# Data Model

Source: [`app/src/types/`](https://github.com/alyomahoney/power-bi-bookmark-visualiser/tree/main/app/src/types)

## AuditReport

The single object the parser produces and the UI consumes.

```ts
interface AuditReport {
  bookmarks: Bookmark[]
  pages: PageLayout[]            // in report page order
  activePageId: string           // '' if unknown
  filename?: string              // added on the main thread
  parseWarnings?: ParseWarning[] // omitted when empty
  toggleGroups?: ToggleGroup[]   // omitted when empty
}
```

## Bookmark

```ts
interface Bookmark {
  id: string
  name: string
  type: BookmarkType
  affectedVisualIds: string[]   // only for "Selected visuals" scope
  hiddenVisualIds: string[]     // hidden in the captured state, applied or not
  suppressDisplay: boolean
  applyOnlyToTargetVisuals: boolean
  filterState: unknown          // actually the whole explorationState
  targetPageId?: string         // set only if the bookmark navigates
  rawPayload: { options: BookmarkOptions; explorationState: unknown }
}

type BookmarkType = 'none' | 'data' | 'display' | 'page'
  | 'data-display' | 'data-page' | 'display-page' | 'all'
type BookmarkAxis = 'data' | 'display' | 'page'
```

## Pages, visuals, groups

```ts
interface PageLayout {
  pageId: string
  pageDisplayName: string
  canvasWidth: number
  canvasHeight: number
  visuals: VisualElement[]
}
interface VisualElement {
  id: string
  visualType: string
  position: { x: number; y: number; width: number; height: number; tabOrder?: number }
}
interface ToggleGroup { id: string; kind: 'pair' | 'set'; bookmarkIds: string[] }
interface ParseWarning { structureName: string; location: string }
```

`explorationState` is typed `unknown` on purpose. Narrow it defensively, as `parseHiddenVisualIds` does.

## Things to remember when changing types

- `demo/sampleReports/sample.json` is a **hand-written `AuditReport`** cast with `as AuditReport`. The compiler will not tell you it is out of date: update it by hand.
- Old reports may be sitting in users' `sessionStorage`. `sessionCache.read()` only rejects entries without `pages`.
- `filterState`, `rawPayload.explorationState` and the raw state are duplicated in the cached JSON. The sample report (57 bookmarks) caches at about 968 kB, so much larger reports may exceed the storage quota.
