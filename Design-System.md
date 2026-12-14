# Design System

Everything is in [`app/src/index.css`](https://github.com/alyomahoney/power-bi-bookmark-visualiser/blob/main/app/src/index.css). Tailwind 4 is configured in CSS; there is **no `tailwind.config.js`** and you should not add one.

## Theming

- Dark is the default. The `.dark` class on `<html>` selects it; a custom variant makes `dark:` follow the class rather than the OS.
- `@theme {}` declares project tokens (with dark values), `:root` sets light values, `.dark` sets dark values again, and `@theme inline` maps shadcn variables to Tailwind utilities.
- **Every colour token must be defined in both `:root` and `.dark`.** The visual-category tokens were once missing from `.dark`, so the canvas silently stayed light.

## Project tokens

| Token | Light | Dark |
|---|---|---|
| `bg-base` | `#FAFAFA` | `#191919` |
| `bg-surface` | `#FFFFFF` | `#242424` |
| `bg-elevated` | `#F5F5F5` | `#2E2E2E` |
| `canvas-surround` | `#EDEDED` | `#141414` |
| `border-subtle` | `#E5E5E5` | `#383838` |
| `border-strong` | `#C0C0C0` | `#505050` |
| `text-primary` | `#0D0D0D` | `#F2F2F2` |
| `text-secondary` | `#666666` | `#A0A0A0` |
| `text-muted` | `#999999` | `#5C5C5C` |
| `visual-chart` | `#DDEAF7` | `#1C2B3A` |
| `visual-pie` | `#EAD9F7` | `#2A1C3A` |
| `visual-card` | `#D9F2E8` | `#1C3A2A` |
| `visual-table` | `#F7EDD9` | `#3A2E1C` |
| `visual-slicer` | `#E8F7D9` | `#2A3A1C` |
| `visual-placeholder` | `#E8E8E8` | `#252525` |
| `visual-card-border` | `#C0C0C0` | `#383838` |

The accent is indigo `#6366F1` (`--primary`, `--ring`). Fonts are system stacks; nothing is downloaded.

## Components

`components/ui/` holds shadcn/ui components (style `radix-nova`, Lucide icons, config in `components.json`). `dropdown-menu.tsx` is **customised**: checkbox items show a bordered box and keep the menu open on select. Re-adding it with the shadcn CLI would overwrite that.

Merge class names with `cn()` from `@/lib/utils`.
