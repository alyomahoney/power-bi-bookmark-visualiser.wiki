# PBIR Format Reference

This describes the parts of PBIR that the app relies on, as observed in the author's sample report. It is **not** an official specification. Microsoft publishes JSON schemas, referenced by the `$schema` field in each file: check those when behaviour differs.

## Folder layout

```
MyReport.Report/
├── definition.pbir                 (not read)
├── definition/
│   ├── version.json                format version  ← checked first
│   ├── report.json                 report filters, theme, settings  (not read)
│   ├── pages/
│   │   ├── pages.json              pageOrder, activePageName
│   │   └── {pageId}/
│   │       ├── page.json           name, displayName, width, height
│   │       └── visuals/{visualId}/visual.json
│   └── bookmarks/
│       ├── bookmarks.json          order and groups
│       └── {bookmarkId}.bookmark.json
├── StaticResources/                (not read)
└── .platform, .pbi/                (not read)
```

IDs are 20-character hex strings.

## bookmarks.json

```json
{ "items": [
  { "name": "<groupId>", "displayName": "Toggle Pairs", "children": ["<bookmarkId>", "<bookmarkId>"] },
  { "name": "<bookmarkId>" }
] }
```

## {id}.bookmark.json

```json
{
  "name": "<bookmarkId>",
  "displayName": "My Bookmark",
  "options": {
    "suppressData": true,
    "suppressDisplay": true,
    "suppressActiveSection": true,
    "applyOnlyToTargetVisuals": true,
    "targetVisualNames": ["<visualId>"]
  },
  "explorationState": {
    "activeSection": "<pageId>",
    "sections": {
      "<pageId>": {
        "visualContainers": {
          "<visualId>": {
            "filters": { "byExpr": [] },
            "singleVisual": { "visualType": "slicer", "display": { "mode": "hidden" }, "objects": {} }
          }
        }
      }
    }
  }
}
```

### `options` are suppression flags

A flag that is **present and true switches that aspect off**. Absent means the bookmark does apply it.

| Flag | Effect when true |
|---|---|
| `suppressData` | Does not apply filters or slicer state |
| `suppressDisplay` | Does not apply visual visibility |
| `suppressActiveSection` | Does not change page |
| `applyOnlyToTargetVisuals` | Scope is "Selected visuals" (`targetVisualNames`) |

`targetVisualNames` may be an empty array even without `applyOnlyToTargetVisuals`; treat that as "all visuals".

### Captured state is wider than what is applied

`explorationState` records the page state at save time **whether or not the bookmark applies it**. A data-only bookmark can still contain `display.mode: "hidden"` entries. Always check `options` before interpreting the state (the canvas does this in `getHiddenByBookmark`).

### Where things live

| Information | Path |
|---|---|
| Navigation target | `explorationState.activeSection` |
| Hidden visual | `explorationState.sections.{page}.visualContainers.{visual}.singleVisual.display.mode == "hidden"` (absent means visible) |
| Filter pane open | `explorationState.objects.merge.outspacePane[0].properties.expanded.expr.Literal.Value` |
| Slicer selection | `...singleVisual.objects.merge.general[0].properties.filter.filter.Where[0].Condition.In.Values` (absent means no selection) |
| `filters.byExpr` | Filter **metadata** (fields), not selected values |

The app does not yet read the filter pane or slicer values; it shows the raw JSON.

## visual.json

```json
{
  "name": "<visualId>",
  "position": { "x": 829.7, "y": 237.9, "z": 10000, "width": 240.4, "height": 219.6, "tabOrder": 10000 },
  "visual": { "visualType": "waterfallChart" },
  "isHidden": true
}
```

`isHidden: true` means the visual is hidden on the saved page. It is different from a bookmark's `display.mode`. Deleted and Selection-pane-hidden visuals look the same. The app drops these from the wireframe, so a bookmark that reveals one has nothing to show.

A visual's title, if set, is at `visual.visualContainerObjects.title[0].properties.text.expr.Literal.Value`. The app does not read it yet.

## Visual type strings that are easy to get wrong

| Product name | `visualType` |
|---|---|
| Card (new) | `cardVisual` (legacy: `card`, `multiRowCard`) |
| Matrix | `pivotTable` |
| Table | `tableEx` |
| Stacked column / clustered column | `columnChart` / `clusteredColumnChart` |
| Button slicer | `advancedSlicerVisual` |
| Input slicer | `textSlicer` |
| ArcGIS map | `esriVisual` |
| Key influencers | `keyDriversVisual` |
| Goals | `scorecard` |
| Smart narrative | `aiNarratives` |
| R visual | `scriptVisual` |
| Paginated report | `rdlVisual` |
| Power Apps / Power Automate | `PowerApps_PBI_CV_<GUID>` / `FlowVisual_<GUID>` (match the prefix) |

## Ideas for detecting problem bookmarks (planned, not built)

| Signal | Possible rule |
|---|---|
| Useless | all three `suppress*` flags true (already shown as `NONE`) |
| Orphaned | targets a visual that is missing or `isHidden` (let the user judge) |
| Duplicate | same page, slicer values and display states |
| Poorly named | matches `/^Bookmark \d+$/`, or words like "final", "temp", "v2" |
