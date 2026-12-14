# Power BI Bookmark Visualiser: Developer Wiki

A browser-only tool for auditing the bookmarks in a Power BI report saved in **PBIR** format. You upload a `.Report` folder, and it shows every bookmark, what kind of thing it changes, which bookmarks toggle each other, and a wireframe of each report page. Nothing is uploaded to a server.

- **Live app:** https://power-bi-bookmark-visualiser.vercel.app
- **Code:** https://github.com/alyomahoney/power-bi-bookmark-visualiser
- **Licence:** MIT

![A bookmark selected in demo mode](images/demo-bookmark-selected.png)

## Taking over? Read in this order

1. [Getting Started](Getting-Started): get it running
2. [Known Issues and Roadmap](Known-Issues-and-Roadmap): what is broken or unfinished
3. [User Guide](User-Guide): what the app does
4. [Architecture](Architecture): how it fits together
5. [PBIR Format Reference](PBIR-Format-Reference): the input format, which drives most of the design
6. [Common Tasks](Common-Tasks): recipes for typical changes

## At a glance

| | |
|---|---|
| Type | Static single-page app, no backend |
| Stack | React 19, TypeScript 6, Vite 8, Zustand 5, React Router 7, Tailwind 4, shadcn/ui, Motion 12 |
| Parsing | In a Web Worker |
| Tests | Vitest + React Testing Library: 712 tests in 40 files |
| Hosting | Vercel |
| All app code | `app/` (run every `npm` command from there) |

## Three things to know before you start

- **Drag-and-drop upload does not work**, although the UI invites it. Click the upload zone and pick the folder instead. See [Known Issues](Known-Issues-and-Roadmap).
- **`npm run lint` currently fails.** Tests and type check pass.
- **Some material is not in the repository.** Planning documents and the large sample report are git-ignored. See [Project History and Handover](Project-History-and-Handover).

_The facts in this wiki describe commit `bb697de` on `main`. If the code and the wiki disagree, the code is right: please fix the wiki._
