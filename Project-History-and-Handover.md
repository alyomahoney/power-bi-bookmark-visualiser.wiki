# Project History and Handover

## How it was built

Built with Claude Code using the [BMAD Method](https://bmad.dev): a product brief, PRD, UX specification and architecture first, then epics and story files implemented one at a time with review.

## History

| Epic | Scope | Status |
|---|---|---|
| 1 | Foundation, design system, app shell | done |
| 2 | Upload and parsing pipeline | done |
| 3 | Bookmark inventory and classification | done |
| 4 | Health scorecard and personas | **deferred to V2** |
| 5 | Wireframe canvas | done |
| 6 | Search, filter, session handling | done |
| 7 | Demo mode | done |
| 8 | Accessibility, telemetry, compliance | done |
| 9 | Post-V1 polish | done |
| 10 | Multi-page navigation | done |

After Epic 10: scroll containment, moving `vercel.json` into `app/`, three-axis bookmark types, per-page visual filter, canvas geometry fixes, many more visual types, and a new icon set.

14 December 2026: fixed folder drag-and-drop and canvas fading, cleared all lint errors, and moved public URLs to the Vercel domain.

## What is not in the repository

These are git-ignored and exist only on the original author's machine. **Ask for them during handover.**

| Path | Contents | Why you want it |
|---|---|---|
| `_bmad-output/planning-artifacts/` | PRD, architecture, UX spec, epics, PBIR schema notes | Requirements and rationale |
| `_bmad-output/implementation-artifacts/` | Story files, sprint status, deferred-work log | Why things were built as they were |
| `_bmad-output/project-context.md` | Coding rules written for AI agents | Conventions. **Parts are out of date** (for example old bookmark types, store shape and canvas props): trust the code |
| `_bmad/`, `.claude/` | BMAD and Claude Code tooling | Only if you continue the same workflow |
| `sales_report_for_bookmarks.Report/` | Sample report | Manual testing |

## Handover checklist

- [ ] GitHub repository and wiki access
- [ ] Vercel project access; confirm Root Directory, production branch and `VITE_PLAUSIBLE_DOMAIN`
- [ ] Plausible account access
- [ ] Decide whether the app needs a custom domain
- [ ] Copy of the sample report and planning documents
- [ ] App runs locally, tests pass, a real report parses
