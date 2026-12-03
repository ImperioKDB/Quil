# Quil — Greenfield frontend task ledger

Updated: 2026-12-03 (WAT). Status: kickoff; no production release.
Progress: 1/12 milestones complete (8.3% by milestone count, not effort).

## Scope and decisions
- Entirely original frontend, brand, tokens, UX and motion; no reuse of legacy visual components.
- Preserve friend's latest engine archive as a reference; do not change upstream/fork main.
- Product: Zero Design Drift; preview is not approval; instance > page > global > default; single authoritative document and validated commands.
- Figma-inspired, original branding; 19 prototype destinations; GitHub-only real authentication when backend contract is approved. Local demo access is not authentication.
- Proposed new private repository: ImperioKDB/quil-frontend; not yet accessible/created. This ledger is temporarily on the existing planning branch; migrate to new repo and make that the canonical ledger.
- Proposed hosting: separate Cloudflare Worker Static Assets; Git-connected previews; no Vercel, no shared Scholars/portfolio bindings. No deployment or billing changes yet.
- Proposed production frontend: React + TypeScript + Vite, compiled Tailwind, selectively customized shadcn/Radix, Lucide, Motion; CodeGraph, Ponytail, Taste, Minimalist for development; React Bits/advanced 3D selectively for marketing. Verify versions/skills before install. No new backend services until contract agreement.

## Baseline evidence
- Uploaded quil-export.zip SHA-256: 6dbc542019576b7e59196654a6909bca0e78ee84c0b363b6e85e0adf1a9c13da.
- ZIP CRC verification PASS; sole entry index.html (139840 bytes), SHA-256 9a14e5e809d1e7ab9300458531ac55c92cb1826f4c4cc50c247faa3ce7e96b95.
- 19 data-view sections; one inline JS script (49461 chars), one custom Tailwind style (29305 chars), Tailwind browser CDN 4.1.14. Duplicate HTML IDs: none. node --check inline JS: PASS.
- Chromium navigation blocked by environment (ERR_BLOCKED_BY_ADMINISTRATOR on file and localhost); visual and functional qualification NOT RUN. Need local browser testing. Existing simulation uses localStorage, mock AI, hash routing, scaled artboards, and no real OAuth. Do not claim production readiness.
- Preserve exact original index.html under prototype/index.html. Do not deploy repository root; only explicit public/build output. Do not commit friend's engine archive or secrets without permission.

## Milestones
- [x] QUIL-001 — Import audit and immutable reference identification (archive integrity and JS syntax checked).
- [ ] QUIL-002 — Create independent private repo, commit reference and task.md, verify remotes, configure Codex skills and pinned toolchain; establish baseline and branch workflow.
- [ ] QUIL-003 — Browser and UX audit of all 19 views; screenshots desktop/mobile, interaction checklist, prioritize defects.
- [ ] QUIL-004 — Approve original brand, logo, typography, light/dark semantic tokens and motion; component gallery with accessibility states.
- [ ] QUIL-005 — Scaffold modular React/TS/Vite frontend; routes, layouts, shared design system, mock adapters; CI typecheck/lint/unit/build.
- [ ] QUIL-006 — Public pages and original marketing motion; all ten enhancements (magnetic, spotlight, tilt, reveal, sticky nav, hover, dropdown, cursors, smooth scroll, back-to-top) plus Design Ripple; mobile/reduced-motion alternatives.
- [ ] QUIL-007 — GitHub-only auth UI/local demo boundary, onboarding, projects, settings, assets; functional mock journeys.
- [ ] QUIL-008 — Workspace canvas, pages, layers, inspector, tools, keyboard, resize/pan/zoom/undo/redo; performance and adversarial checks.
- [ ] QUIL-009 — AI intake/variants, preview vs commit, decision scope, Design Ripple, stale/cancel/failure handling.
- [ ] QUIL-010 — Engine integration contract with maintainer; validated command/store/provider/repository adapters; real GitHub OAuth only after secure backend/session agreement; no invented APIs.
- [ ] QUIL-011 — Cloudflare isolated preview, CI and environment setup; release qualification (E2E, accessibility, performance, security, responsive, error states, rollback); no public release before approval.
- [ ] QUIL-012 — Handoff with docs, component inventory, integration guide, demo and test evidence; approved release and ownership transfer plan.

## Workflow
- Keep this ledger current at each checkpoint: milestone status, actual checks, commit/PR, blockers, next action. Never mark tests passed without evidence.
- main = reviewed stable baseline; feat/* and fix/* = scoped PRs; previews for evaluation. Protect main where supported. No force push, no production deploy or paid changes without authorization.
- Preserve the static export; build new source independently. Start with local demo only. Use non-sensitive fixtures. Keep secrets outside Git, no production credentials in previews.
- Next action: create new private repo (or grant connector access if already created), import starter files, then local baseline and tooling inventory. Cloudflare preview only after first baseline check.
