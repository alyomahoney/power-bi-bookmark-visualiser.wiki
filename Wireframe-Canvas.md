# Wireframe Canvas

Source: [`app/src/features/wireframe/`](https://github.com/alyomahoney/power-bi-bookmark-visualiser/tree/main/app/src/features/wireframe)

| File | Role |
|---|---|
| `WireframeCanvas.tsx` | picks the page, sizes the box, works out each visual's state |
| `VisualCard.tsx` | draws one visual: background, ring, glow, icon, label |
| `VisualIcon.tsx` | picks the glyph for a type, or the placeholder question mark |
| `getHiddenByBookmark.ts` | which visuals a bookmark would actually hide |
| `visualTypes.ts` | registry of category, display name, glyph name; `computeIconLayout` |
| `wireframeLayout.ts` | coordinate scaling |
| `PageTabStrip.tsx` | page tabs |
| `shared/components/icons/PowerBiIcon.tsx` | SVG glyphs |

## Geometry: read this before touching layout

- **Both axes are divided by the canvas *width*.** So x runs 0–100 and y runs 0–`100 × height/width`, and one unit is the same length in both directions.
- The SVG `viewBox` is `0 0 100 {100 × H/W}` with `preserveAspectRatio="xMidYMid meet"`.
- The box keeps the page's aspect ratio using CSS container units: `width: min(100cqw, 100cqh × W/H)` inside a `containerType: size` parent.

Two earlier bugs came from getting this wrong: visuals mispositioned on non-square pages, then stretched circles and text. Do not "simplify" it to a 100×100 viewBox or to `width:100%` plus `max-height`.

## Visual state

```
isHidden        = id in getHiddenByBookmark(bookmark)       → opacity 0.12
isAffected      = !isHidden && id in affectedVisualIds
ring            = isAffected && type has 'display'          → indigo stroke, 0.3
glow            = isAffected && type has 'data'             → pulsing fill (static if reduced motion)
```

`getHiddenByBookmark` exists because `hiddenVisualIds` records what was hidden when the bookmark was **saved**, whether or not the bookmark applies it:

- no Display axis → nothing is faded
- "All visuals" → every recorded hidden visual is faded
- "Selected visuals" → only recorded hidden visuals that are also targets

Hidden wins over affected. `data-canvas-state` on the SVG is `empty`, `bookmark-selected` or `animating`; pointer events are off while animating. Card entrance is staggered by 20 ms, capped at 100 ms.

## Icon and label layout

`computeIconLayout(x, y, w, h, showLabel)` treats icon and label as one vertically centred block. If the icon would be smaller than `MIN_ICON_SIZE` (1.6 units) it returns `null` and only the label is drawn (centred). Hiding labels gives the icon more room.

## Visual type registry

47 built-in types are registered in three parallel maps in `visualTypes.ts`:

| Map | Maps type to |
|---|---|
| `VISUAL_TYPE_CATEGORY` | colour category |
| `VISUAL_DISPLAY_NAME` | label |
| `POWER_BI_ICON_NAME` | glyph in `PowerBiIcon` (read via `getVisualIconName`) |

Categories: `charts`, `pie`, `cards`, `tables`, `slicers`, `placeholder`. Power Apps and Power Automate are matched by prefix. Anything else shows as **Unknown Visual** in the placeholder style. A test requires that no registered type uses the `placeholder` category.

## PowerBiIcon

48×48 glyphs stored as SVG markup strings, coloured with `currentColor` plus one accent through the `--ac` CSS variable. The markup is injected with `dangerouslySetInnerHTML`; this is safe only because every string is a constant in the source. **Never feed report data into it.**
