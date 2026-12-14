# Common Tasks

## Add a visual type

1. In `features/wireframe/visualTypes.ts` add the type string to `VISUAL_TYPE_CATEGORY` (not `placeholder`), `VISUAL_DISPLAY_NAME` and `POWER_BI_ICON_NAME`.
2. If no glyph fits, add one to `shared/components/icons/PowerBiIcon.tsx` (both the `PowerBiIconName` union and `ICONS`).
3. Update the expectations in `visualTypes.test.ts`.

Find the types a report uses (run inside the `.Report` folder):

```bash
grep -rhoE '"visualType": *"[^"]+"' definition/pages | sort | uniq -c
```

## Support another PBIR version

1. Compare the new JSON schemas with [what the parser reads](PBIR-Format-Reference).
2. Add the version to `SUPPORTED_SCHEMA_VERSIONS` in `constants/schemas.ts`.
3. Test against a real report saved in that version. Do not just widen the list: the check exists to prevent quietly wrong results.

## Add a bookmark field

1. `types/audit.ts`: add it to `Bookmark`.
2. `workers/parsing/bookmarkParser.ts`: derive it, narrowing `unknown` defensively.
3. `__fixtures__/builders/bookmarkBuilder.ts`: add a default and a `with…` method.
4. `features/demo/sampleReports/sample.json`: add it by hand.
5. Consider stale `sessionStorage` entries (`sessionCache.read`).

## Add a filter

1. State and action in `filterStore.ts` (include it in `clearFilters`), hooks in `hooks.ts`.
2. A presentational component in `features/audit/`.
3. Wire it in **both** `AuditPage.tsx` and `DemoPage.tsx`: toolbar, `filteredBookmarks`, "Clear filters" condition and empty-state condition. Also add the new value to `useRovingIndex` so the list focus resets.

## Change anything in the audit layout

`AuditPage.tsx` and `DemoPage.tsx` duplicate the markup and logic. Change both. Extracting a shared layout is a worthwhile refactor.

## Add a route

Register it in `router/index.tsx`. `vercel.json` already rewrites every path to `index.html`. Decide whether it belongs in `sitemap.xml` or should be `noindex`.

## Add an external resource

The CSP in `app/vercel.json` blocks everything except the app itself and Plausible. Think hard before loosening it: "nothing leaves your browser" is the product's main promise.

## Code conventions

- No `enum` (`erasableSyntaxOnly`): use string literal unions
- `interface` for entities, `type` for unions; `import type` for types
- `@/` means `src/`
- Import from `react-router`, not `react-router-dom`
- Store access through `store/hooks.ts`
- User-facing copy is meant to live in `constants/errorMessages.ts`; in practice much of it is still inline
- Tests co-located, no `__tests__/` folders

## Before opening a pull request

See `CONTRIBUTING.md`: lint, build and tests must all pass.

ESLint ignores `dist` and `coverage`, and switches off `react-refresh/only-export-components` for the shadcn files in `components/ui/`, which export variant helpers next to their components.
