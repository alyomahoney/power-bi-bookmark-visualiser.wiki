# State Management

Four small Zustand stores in [`app/src/store/`](https://github.com/alyomahoney/power-bi-bookmark-visualiser/tree/main/app/src/store). Components use the hooks in `hooks.ts`, not the stores directly.

| Store | State | Persisted |
|---|---|---|
| `auditStore` | `auditReport`, `selectedPageId` | report only, via `sessionCache` |
| `uiStore` | `theme`, `showVisualLabels`, `parseError`, `isParsing`, `parseProgressStep`, `selectedBookmarkId` | theme and labels in `localStorage` |
| `filterStore` | `searchQuery`, `selectedTypes`, `selectedVisualIdsByPage` | no |
| `demoStore` | `isDemoMode` | no |

`setAuditReport` also sets `selectedPageId` to the report's `activePageId`.

## Hooks with behaviour in them

| Hook | What it does |
|---|---|
| `useEffectivePageId()` | `selectedPageId ?? activePageId ?? ''` (used for tabs) |
| `useActivePageLayout()` | that page's layout, falling back to `pages[0]` |
| `useSelectBookmarkWithNavigation()` | switches to `targetPageId` if present, then selects. Deselecting does not switch back. |
| `useSelectedVisualIds(pageId)` | returns a **frozen constant** when empty. Do not replace it with `?? []`: a new array on each call causes an infinite render loop. |

## Persistence keys

| Key | Storage | Content |
|---|---|---|
| `pbi-bookmark-audit` | session | the whole `AuditReport` |
| `pbi-bookmark-app-theme` | local | `dark` or `light` |
| `pbi-bookmark-app-show-visual-labels` | local | `true` or `false` |

The theme key is **also hard-coded in `index.html`**, in an inline script that sets the theme before React loads to avoid a flash. Change both together.

## Flows

**Refresh on `/audit`:** the store is empty → read `sessionCache` → hydrate, or redirect to `/`.

**Upload New File:** `exitDemoMode` → `selectBookmark(null)` → `clearAudit` → `clearFilters` → `sessionCache.clear` → navigate to `/` with `focusUpload`.

**Demo:** `DemoPage` mounts → `loadDemoReport()` writes `sample.json` into `auditStore`. No worker, no `sessionStorage`. Because it shares `auditStore` with real uploads, see the leakage note in [Known Issues](Known-Issues-and-Roadmap).
