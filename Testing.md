# Testing

```bash
cd app
npm test              # watch
npm test -- --run     # once
npm run test:coverage
```

At `bb697de`: 40 files, 712 tests passing, no type errors. Coverage: statements 90%, branches 84% (thresholds 80% and 75%).

## Setup (`vitest.config.ts`)

- Environment **happy-dom**; globals on; `jest-dom` matchers from `src/setupTests.ts`
- Vitest type checking is enabled, so `*.test-d.ts` files run too
- `motion/react` is aliased to `src/__mocks__/motion.ts`
- Coverage uses `all: false`: files no test imports are **not** counted

Error output about "JavaScript file loading is disabled" (Plausible script, external assets) is noise from happy-dom refusing to load scripts; the run still passes.

## Helpers

- `__fixtures__/builders/bookmarkBuilder.ts`: `buildBookmark().withType('display').build()`
- `__fixtures__/builders/reportBuilder.ts`: `makeReport({ ... })`
- The `__fixtures__/*.pbip` files are leftovers: nothing references them.

## Limits of the suite

- The Motion mock drops `initial`, `animate` and `transition`, so opacity, glow animation and the `animating` state cannot be asserted. Assert on attributes such as `stroke` or `data-glow`.
- Drag-and-drop tests mock `dataTransfer`, which is why they pass while the real feature fails.
- Parser tests use hand-built input, not a real report folder.
- There are **no end-to-end tests** and no CI.

## Manual check before a release

1. Upload a real report with the folder picker; check the counts.
2. Visit every page tab; look for "Unknown Visual" and misplaced cards.
3. Select a display, a data, a page and a `NONE` bookmark.
4. Refresh on `/audit`; then "Upload New File".
5. Check both themes and `/demo`.
