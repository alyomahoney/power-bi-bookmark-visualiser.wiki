# User Guide

## Who it is for

Power BI developers and consultants who inherit a report full of bookmarks and need to work out what each one does without clicking through Power BI Desktop.

## Background: what a bookmark captures

A Power BI bookmark can capture **Data** (filters, slicer selections), **Display** (which visuals are hidden) and **Current page** (navigation). Each can be switched off. A bookmark can also apply to **All visuals** or only to **Selected visuals**. The app reads those settings and presents them.

## Landing page

![Landing page](images/landing.png)

Upload a folder, or choose **Try the demo** for a built-in sample (6 bookmarks, 2 pages).

## Audit view

![Audit view in demo mode](images/demo-overview.png)

**Left panel**

- **Search** filters by bookmark name, ignoring case.
- **Type** filter: Data, Display, Page. A bookmark matches if it has **any** ticked axis.
- **Visual** filter: lists the visuals on the current page. A bookmark matches if it targets **any** ticked visual. Only "Selected visuals" bookmarks can match. Each page remembers its own selection.
- The list is split into **All Visuals** and **Selected Visuals** by the bookmark's scope.
- A chain-link icon marks members of a toggle pair or set.

**Badges**

| Badge | Captures |
|---|---|
| `DATA` / `DISP` / `PAGE` | one of the three |
| `DATA/DISP`, `DATA/PAGE`, `DISP/PAGE` | two |
| `ALL` | all three |
| `NONE` | nothing: applying it has no effect |

**Right panel**

- **Page tabs** (hidden for single-page reports).
- **Wireframe** of the page: each visual drawn at its real position, with an icon and type name, coloured by category.
- **Labels toggle** (tag icon) hides or shows the names.
- **Reset to Default** clears the selection and returns to the report's saved active page.
- **Detail panel** for the selected bookmark: affected visual IDs (display bookmarks) and the captured state as raw JSON (data bookmarks).

## Selecting a bookmark

![Chart View selected: the line chart is outlined and the table is dimmed](images/demo-bookmark-selected.png)

| What you see | Meaning |
|---|---|
| Faded visual | Hidden in the state the bookmark captured |
| Indigo outline | Targeted by a "Selected visuals" bookmark that applies Display |
| Pulsing glow | Targeted by a "Selected visuals" bookmark that applies Data |
| Canvas jumps to another page | The bookmark applies Current page |

Click the bookmark again (or press Escape in the list) to deselect.

Caveats worth knowing when reading the canvas are listed in [Known Issues](Known-Issues-and-Roadmap): in particular, "All visuals" bookmarks get no outline or glow, and fading is applied even for bookmarks that do not apply Display.

## Keyboard

| Key | Where | Action |
|---|---|---|
| Tab (first press) | Audit / demo | Reveals "Skip to bookmark list" |
| Up / Down | Bookmark list | Move focus |
| Enter / Space | Bookmark list | Select or deselect |
| Escape | Bookmark list | Deselect |
| Left / Right | Page tabs | Switch page (wraps) |
| Enter / Space | Upload zone | Open folder picker |

## Themes

Dark by default, with a light toggle. The choice and the label toggle are remembered in `localStorage`.

![Light theme](images/demo-light.png)
