# Quil frontend overhaul — Phase 0 preparation

Status: PREPARATION ONLY; implementation not approved. Baseline fork/upstream main: 8f93c7887e3b31d871ca7f751d010d06b5654fa4 (both observed at same commit). This is a static source audit, not a runtime qualification.

## Objective
Deliver an elegant, accessible, desktop-first AI-assisted design workspace with a complete frontend and explicit integration boundaries for the maintainer. Preserve Zero Design Drift, scoped decisions, explicit approvals, and the existing typed command bus. No production backend changes, dependency additions, or shared contract changes without maintainer approval.

## Evidence and risks
- P0: src/pages/Workspace.tsx loads by route ID but discards the loaded object, initializes emptyProject() (src/core/fixtures.ts uses proj-local), and silently creates Demo on missing/failed loads. Recovery state is never set in the inspected route. Test route identity, isolation, reload, missing and corrupt project, recovery/export and cleanup before release.
- P0: src/app/workspace/CanvasCard.tsx is empty; CanvasCol renders it without renderer or selection binding. Existing src/app/editor.tsx and renderer/gesture/overlay modules must be evaluated and reused, not blindly deleted.
- P0: TopBar buttons lack handlers; QuickTools ignores store and toggles local tool selection; AIRail has no store prop; IntakeDock is a placeholder; DesignRiley selects first page and keeps its own selected ID. Connect through a single UI controller and command bus; do not duplicate document state.
- P1: src/router.tsx routes /, /p/:projectId, /settings, /new publicly, while Projects is not mounted and Projects.tsx navigates to /new/1, which is not declared. Establish canonical navigation and auth mode with maintainer.
- P1: AGENTS.md specifies dark/violet Archivo/Inter; design/DESIGN.md calls light/blue frozen; workspace redesign.md and src/ui/tokens.css use dark espresso/porcelain and mono fonts. Resolve with maintainer before changing tokens; current dark direction is provisional. Some current text tones are likely too low contrast; verify with actual WCAG tests. Missing token references (e.g. --quil-space-8 and --quil-heading-1 in Projects) need inventory.
- P1: Shell fixed columns 305px + 300px, fixed canvas calc width and duplicated header offsets risk cramped or clipped layout. Measure actual browser at desktop sizes and define narrow-screen fallback.
- P1: Supabase mentioned in PRODUCT.md / .env.example, but package.json has no Supabase client dependency and router shows no auth guard. Verify actual auth implementation/requirements; no invented cloud API. Review BYOK storage, provider validation and failure paths without secrets.
- P1: package.json has no build script; no .github workflows in baseline tree. There are 54 files under tests/ including app/core/persistence and UI tests; none executed in this audit. Establish baseline before changing source.
- P2: src/app/store.ts is tied to singleton projectRepository; pending command type uses any; inspect leadership, failed flush retries, teardown and state subscriptions. Scope any fixes separately; no contract changes without approval.

## Proposed design direction (pending approval)
Premium professional creative tool, not a marketing animation showcase. Dark espresso/graphite or refined neutral surfaces, restrained single brand accent, legible proportional UI typography with mono reserved for commands/technical detail, intentional canvas grid, coherent spacing, concise iconography. Distinguish chrome from user-generated artboard styles. Existing owner-approved visual constraints take precedence until explicitly reconciled. Motion only for useful state changes, short duration, reduced-motion support. Landing and onboarding responsive to 360px, workspace desktop-first >=1100px, narrow viewport meaningful fallback (not a promise of full mobile editing).

## Integration architecture
UI components -> app-level workspace controller (selection/tool/viewport/panel state only) -> QuilStore.dispatch -> core applyCommand/resolve -> renderer. Existing ProjectRepository (IndexedDB) remains behind persistence boundary; existing AIProvider and VariantProvider interfaces are seams for real/mock adapters. If future remote backend is required, specify actual transport/auth/session/error/revision contracts with maintainer, validate wire payloads, use explicit mode configuration and do not silently mock production failures. No direct network or DB calls inside visual primitives. No new document store. No plaintext BYOK storage or secrets in screenshots, logs, commits. Keep project/page/element IDs and revision semantics.

## Phased work and acceptance
- [x] QUIL-000 Repository inventory and preliminary static audit.
- [ ] QUIL-001 Local baseline: clean clone, pinned SHA, npm ci, typecheck/lint/test/bench, vite build, local browser evidence and route/feature inventory. Record actual results and pre-existing failures. Read AGENTS, PRODUCT, workspace specs, design docs, docs/PERF and SECURITY in full.
- [ ] QUIL-002 Agree canonical product flow/theme/token spec, layout at 1440/1280/1100 and 360/768 for landing; document old/new route ownership, keyboard map and component inventory. Approve before implementation.
- [ ] QUIL-003 Design system and component/state gallery: buttons, inputs, menus, cards, tabs, status, dialog, tooltips, focus, disabled, loading/error/empty/read-only. Validate contrast and token references.
- [ ] QUIL-004 Workspace foundation: correct project load and recovery; shell, resizable/collapsible rails if approved, viewport, existing renderer and overlays, shared selection, actual tools, page navigation, undo/redo; test command/gesture behavior and performance.
- [ ] QUIL-005 Intake + AI: stage-aware dock, review, provider status, prompt/variant proposals/preview/approval/rejection, stale/cancel/error states. Verify real vs deterministic mock behavior.
- [ ] QUIL-006 Landing/projects/settings/auth surfaces: consistent brand, working navigation, project create/open, BYOK and auth contract; no live credentials or invented API.
- [ ] QUIL-007 Qualification: full regression, accessibility keyboard/contrast/reduced motion, browser screenshots and interaction tests, perf contract from docs/PERF.md (drag <10 ms/frame, committed instance edit ~16 ms, page/global <50 ms, undo/redo <32 ms, preview swap <50 ms; measure rather than assume), production Vite build, smoke and security review. Record pre-existing failures separately; no false green.
- [ ] QUIL-008 Handoff: architecture, actual integration contract table, .env.example and safe local instructions, mock fixture guide, demo screenshots, known limits, changes and test evidence. PR to fork for review; upstream PR only on explicit instruction.

## Workflow and scope
Plan branch only; create implementation branch after baseline and approval. Small test-first changes, no deletion until equivalent behavior proven, no pushing upstream/main, no force pushes. Each milestone has a checkpoint and evidence. Update this checklist and record baseline commands/results. Before adding dependencies, changing shared interfaces, scope semantics, security/auth, or sending user data to a new destination, seek approval per AGENTS.md.
