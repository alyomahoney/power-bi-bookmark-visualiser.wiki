# Architecture

## Shape of the system

A static React SPA. There is no backend, database or API. The only external request the app can make is to `plausible.io`, enforced by a Content Security Policy.

```mermaid
flowchart LR
  A["Folder picker<br/>UploadZone"] --> B["UploadPage"]
  B --> C["useParserWorker"]
  C -- "PARSE_FILE (File objects)" --> D["pbir.worker"]
  D -- "PROGRESS / SUCCESS / ERROR" --> C
  C --> E[("sessionStorage<br/>via sessionCache")]
  C --> F["auditStore"]
  G["sample.json"] --> H["demoStore"] --> F
  F --> I["AuditPage / DemoPage"]
  J["uiStore, filterStore"] <--> I
  I --> K["WireframeCanvas"]
```

## Repository layout

```
/
├── app/                     all application code
│   ├── vercel.json          SPA rewrite + CSP headers
│   ├── vite.config.ts       build config, @ alias
│   ├── vitest.config.ts     test config, motion mock alias
│   └── src/
│       ├── main.tsx         entry: telemetry, then React
│       ├── App.tsx          browser gate, ErrorBoundary, TooltipProvider, router
│       ├── router/          the three routes
│       ├── features/
│       │   ├── upload/      landing page, upload zone, progress and error states
│       │   ├── audit/       bookmark list, filters, detail panel, AuditPage
│       │   ├── wireframe/   canvas, visual cards, page tabs, visual type registry
│       │   └── demo/        DemoPage and sample.json
│       ├── workers/         worker entry, React hook, parsing/ modules
│       ├── store/           four Zustand stores + hooks.ts
│       ├── shared/          cross-feature components, icons, utils, links
│       ├── components/ui/   shadcn/ui components
│       ├── types/           domain, worker protocol and error types
│       ├── constants/       size limit, schema versions, some UI copy
│       ├── lib/utils.ts     cn() class merger
│       ├── __fixtures__/    test builders
│       └── __mocks__/       Motion stub
├── README.md, CONTRIBUTING.md, LICENSE
```

Tests sit next to the file they test.

## Routes

| Path | Component | Indexed by search engines |
|---|---|---|
| `/` | `UploadPage` | yes |
| `/demo` | `DemoPage` | yes |
| `/audit` | `AuditPage` | no (`noindex` added at runtime, and disallowed in `robots.txt`) |

## Boundaries the code keeps

| Boundary | Rule |
|---|---|
| Worker | Receives `File` objects, returns a typed `AuditReport` or `WorkerError`. No DOM, store or storage access. |
| Stores | Components read them through `store/hooks.ts`. |
| `sessionStorage` | Only `shared/utils/sessionCache.ts` touches it. |
| Telemetry | Only `shared/utils/telemetry.ts`. |
| Animation | `motion/react` is imported only by `WireframeCanvas.tsx` and `VisualCard.tsx`. |

## Key design decisions

| Decision | Why | Consequence |
|---|---|---|
| Parse entirely in the browser | Reports are confidential client material | No server cost or data handling; limited by browser memory and storage |
| Web Worker | Keep the UI responsive while reading many JSON files | A typed message protocol |
| Folder upload (`webkitdirectory`) | PBIR is a folder of many files | `.pbix` and ZIP are not supported |
| Strict schema version check | Silently wrong audit results are worse than an error | New PBIR versions are rejected until added |
| SVG wireframe rather than real rendering | Only layout and visibility are needed; no data model is available | Visuals are placeholders with icons |
| `sessionStorage` cache | Survive a refresh without keeping client data after the tab closes | Quota limits, no versioning |
