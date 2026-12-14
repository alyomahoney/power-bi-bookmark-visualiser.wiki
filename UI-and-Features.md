# UI and Features

## Component tree (audit view)

```
AuditPage  (DemoPage is a near copy)
├── header: AppLogo, filename, count, Upload button, ThemeToggle
├── nav (220 px)
│   ├── BookmarkSearchInput
│   ├── BookmarkTypeFilter, BookmarkVisualFilter, "Clear filters"
│   ├── parse warning banner
│   └── listbox: GroupedBookmarkList → BookmarkListItem
└── section
    ├── PageTabStrip
    ├── VisualLabelsToggle, Reset to Default
    ├── WireframeCanvas → VisualCard
    └── BookmarkDetail (when selected, fixed 256 px)
```

## Upload feature

| Component | Role |
|---|---|
| `UploadPage` | chooses between upload zone, progress, and error states; owns the size dialog |
| `UploadZone` | click, keyboard and drag-and-drop. `webkitdirectory` is set via a callback ref because React's types lack it |
| `readDroppedFolder` | reads a dropped folder. See below |
| `ParseProgressState` | four-step progress with `aria-live` |
| `FileSizeWarning` | modal that must be answered |
| `SchemaErrorMessage`, `MalformedFileError` | focus themselves and use `role="alert"` |
| `ZeroTrustBadge`, `TelemetryDisclosure` | privacy copy; their links stop click propagation so they do not open the picker |

### Dropped folders

A dropped folder is **not** expanded by the browser: `dataTransfer.files` holds one placeholder for the folder itself. `readDroppedFolder` walks the `FileSystemEntry` tree instead, calling `readEntries` until it returns an empty batch (Chromium returns at most 100 at a time), and sets `webkitRelativePath` on each file so that the rest of the app cannot tell a drop from a picker selection. Verified in Chrome; not yet tried in Firefox or Safari.

## Audit feature

- Filter components are **presentational**: they take values and callbacks. `AuditPage` does the store wiring.
- Filtering is derived with `useMemo`, in order: search, type (OR across axes), visual (OR across visuals, current page only).
- The list uses **roving tabindex** (`useRovingIndex`). The index is held in both state and a ref so key handlers never read a stale value, and it resets whenever the report or a filter changes.
- Visual filter labels get `#1`, `#2` suffixes when types repeat.
- The page is bounded with `h-dvh flex flex-col` so that the list scrolls, not the whole page. Keep that wrapper.

## Browser gate

`App.tsx` calls `detectUnsupportedBrowser()` before rendering the router. Minimums: Chrome 109, Edge 109, Firefox 110, Safari 16. Unknown browsers are let through.

Note that [Tailwind CSS 4 states a higher baseline](https://tailwindcss.com/docs/compatibility) (Chrome 111, Safari 16.4, Firefox 128), so the gate is more lenient than the styling.

## Accessibility conventions

- Skip link to the bookmark list
- `listbox`/`option`, `tablist`/`tab`, grouped list with labels
- Only `tabIndex` 0 or -1
- Icon-only buttons have `aria-label`
- Meaning is never carried by colour alone (badges have text, toggles have icons)
- Reduced motion is respected both in components and by a CSS safety net

## Error boundary

`ErrorBoundary` wraps the app and shows the error message. It is deliberately minimal and unstyled.
