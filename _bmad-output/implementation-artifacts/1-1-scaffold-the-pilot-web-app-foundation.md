# Story 1.1: Scaffold the Pilot Web App Foundation

Status: done

## Story

As a product owner,  
I want the selected Next.js + Supabase starter initialized with the project design system foundation,  
so that all future learner, tutor, capstone, and owner features are built on the agreed architecture.

## Acceptance Criteria

1. Given the repository is ready for implementation, when the starter setup is completed, then the app uses Next.js App Router, TypeScript, Tailwind CSS, Supabase integration, and shadcn/ui initialization.
2. The project includes the agreed top-level folders for `app`, `components`, `lib`, `content`, `docs/source-corpus`, `scripts`, `supabase`, `tests`, and `types`.
3. `.env.example` documents required Supabase and AI provider variables without real secrets.
4. Lint, typecheck, and build commands are available through `package.json`.
5. A CI workflow is present so the foundation can be checked with install, lint, typecheck, and build in later commits.

## Requirements Traceability

- Epic source: Epic 1, Story 1.1 in `_bmad-output/planning-artifacts/epics.md`.
- PRD FRs supported by the scaffold foundation: FR1, FR46, FR47, FR50, FR57, FR58, FR59, FR61, FR62.
- NFRs supported by this foundation: NFR10, NFR11, NFR12, NFR13, NFR15, NFR17, NFR18, NFR19, NFR37, NFR40.
- UX decisions to preserve while scaffolding: UX-DR1, UX-DR6, UX-DR20, UX-DR21, UX-DR22, UX-DR25, UX-DR27, UX-DR28, UX-DR30.
- Readiness note addressed: Story 1.1 must explicitly include CI setup and copy relevant FR/NFR/UX references into the story file.

## Tasks / Subtasks

- [x] Scaffold the application under `learning-ai-agent/` from the workspace root. (AC: 1)
  - [x] Use the Supabase Next.js starter rather than a plain Next.js starter.
  - [x] Confirm the generated app uses the App Router, TypeScript, Tailwind CSS, and Supabase cookie-based Next.js integration.
  - [x] Do not overwrite or move existing planning workspace directories: `.agents/`, `_bmad/`, `_bmad-output/`, or root-level `docs/`.
- [x] Initialize shadcn/ui in the generated app. (AC: 1)
  - [x] Keep shadcn primitives under `components/ui/`.
  - [x] Do not build feature UI yet beyond starter-level proof that the design system is initialized.
- [x] Create or verify the required project directories. (AC: 2)
  - [x] Ensure application-root directories exist for `app`, `components`, `lib`, `content`, `docs/source-corpus`, `scripts`, `supabase`, `tests`, and `types`.
  - [x] If the starter uses `src/app`, preserve the starter convention and create a lightweight compatibility note in the story completion record; otherwise use root `app/` as specified by architecture.
  - [x] Keep `docs/source-corpus/` inside the app root and separate from root-level planning/reference docs.
- [x] Add environment variable documentation. (AC: 3)
  - [x] Create or update `learning-ai-agent/.env.example`.
  - [x] Include placeholders only; never commit real project URLs, keys, service-role tokens, or AI provider secrets.
- [x] Add foundation scripts and CI. (AC: 4, 5)
  - [x] Ensure `package.json` exposes `dev`, `build`, `start`, `lint`, and `typecheck`.
  - [x] Add `.github/workflows/ci.yml` for dependency install, lint, typecheck, and build.
  - [x] Do not add fake passing test scripts. Add Vitest/Playwright test jobs only when those tools are actually installed in a later story.
- [x] Verify the scaffold. (AC: 1, 4, 5)
  - [x] Run lint, typecheck, and build from `learning-ai-agent/`.
  - [x] Record any skipped verification and the exact reason in the Dev Agent Record.

## Dev Notes

### Current Workspace State

- The current workspace contains BMad planning artifacts and supporting docs, but no application code has been scaffolded yet.
- The workspace is not currently a git repository, so git-based previous implementation intelligence is not available for this first story.
- No previous story file exists. There are no established implementation files to preserve.

### Application Root Decision

Scaffold the actual web app into:

```text
learning-ai-agent/
```

This matches the architecture project tree and prevents the scaffold command from overwriting the existing BMad workspace contents. After scaffolding, paths in implementation code should be interpreted relative to `learning-ai-agent/` unless explicitly noted otherwise.

### Required Scaffold Commands

Use current official setup patterns:

```powershell
pnpm create next-app@latest learning-ai-agent --example with-supabase
Set-Location learning-ai-agent
pnpm dlx shadcn@latest init
```

Official docs context:

- Next.js `create-next-app` supports `pnpm create next-app [project-name] [options]`, TypeScript by default, Tailwind by default, and App Router via `--app`.
- Supabase recommends the Next.js `with-supabase` example for a Next.js app preconfigured with cookie-based auth, TypeScript, and Tailwind CSS.
- shadcn/ui recommends `pnpm dlx shadcn@latest init` for an existing Next.js project and expects the default `@/*` import alias.

If the generated starter already contains parts of shadcn-compatible setup, do not duplicate files unnecessarily. Prefer the CLI output and keep changes minimal.

### Architecture Guardrails

- Selected stack: Next.js App Router, React, TypeScript, Tailwind CSS, shadcn/ui, Supabase Auth/Postgres/RLS/pgvector, Vercel deployment path.
- Use server-side Supabase clients for authenticated server data access in later stories.
- Keep Supabase service-role and AI provider credentials server-only. Do not expose them through `NEXT_PUBLIC_*`.
- Keep route handlers/server actions under Next.js App Router conventions.
- Do not introduce tRPC, a separate backend service, a hosted notebook runtime, real-time production monitoring, SCADA/historian integration, or arbitrary uploads in this story.
- Root config owns build, lint, TypeScript, Next.js, shadcn/ui, and CI.

### Required Directory Shape

Create or verify this application-root shape:

```text
learning-ai-agent/
  app/
  components/
    ui/
  content/
  docs/
    source-corpus/
  lib/
    supabase/
  scripts/
  supabase/
  tests/
  types/
```

If the Supabase starter generates additional folders, keep them unless they conflict with the architecture. If it generates a `src/` layout, adapt consistently and document the final layout in the Dev Agent Record.

### Environment Variables

`learning-ai-agent/.env.example` must document placeholders for at least:

```bash
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
AI_PROVIDER_API_KEY=
NEXT_PUBLIC_SITE_URL=
```

If the current Supabase starter uses a renamed public key variable such as `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, include that variable too and keep the generated code consistent. Do not remove starter-required environment names without updating the code that reads them.

### CI Requirements

Add a GitHub Actions workflow at:

```text
learning-ai-agent/.github/workflows/ci.yml
```

Minimum CI checks for this story:

- Install dependencies with pnpm.
- Run `pnpm lint`.
- Run `pnpm typecheck`.
- Run `pnpm build`.

Architecture later expects Vitest and Playwright smoke flows, but this story should only add those CI jobs if their dependencies and scripts are actually installed by the scaffold work.

### UX Foundation

- The scaffold is not the full Guided Learning Workspace shell. Story 1.5 owns the learner workspace shell.
- However, do not choose defaults that block the selected UX direction: desktop-first three-region workspace, calm professional visual system, dense but readable layout, accessible labels/focus states, bilingual Vietnamese-English text support, and no production alarm/dashboard visual language.
- Cards should remain for repeated items later; avoid building decorative page-section cards in starter cleanup.

### Testing

Before marking implementation complete, run from `learning-ai-agent/`:

```powershell
pnpm lint
pnpm typecheck
pnpm build
```

If dependencies cannot be installed due to network restrictions, request approval/escalation rather than replacing the setup with local mock files.

### Source References

- `_bmad-output/planning-artifacts/epics.md`: Story 1.1, Epic 1 FR coverage, Additional Requirements.
- `_bmad-output/planning-artifacts/architecture.md`: Starter Template Evaluation, Core Architectural Decisions, Implementation Patterns, Project Structure & Boundaries, Implementation Handoff.
- `_bmad-output/planning-artifacts/ux-design-specification.md`: Design System Foundation, Chosen Direction, Component Strategy, Responsive Design & Accessibility.
- `_bmad-output/planning-artifacts/implementation-readiness-report-2026-05-11.md`: READY status and Story 1.1 CI/traceability notes.
- Next.js official docs: `https://nextjs.org/docs/app/api-reference/cli/create-next-app`
- Supabase official docs: `https://supabase.com/docs/guides/getting-started/quickstarts/nextjs`
- shadcn/ui official docs: `https://ui.shadcn.com/docs/installation/next`

## Dev Agent Record

### Agent Model Used

Codex

### Debug Log References

- `pnpm.cmd create next-app@latest learning-ai-agent --example with-supabase --use-pnpm --yes`
- `pnpm.cmd install`
- `pnpm.cmd lint`
- `pnpm.cmd typecheck`
- `pnpm.cmd build`

### Completion Notes

- Scaffolded the application in `learning-ai-agent/` using the Supabase Next.js starter.
- Verified App Router, TypeScript, Tailwind CSS, Supabase helpers, and shadcn/ui component setup.
- Added required foundation folders using `.gitkeep` placeholders.
- Added `.env.example` placeholders for Supabase, service-role, AI provider, and site URL variables.
- Added `typecheck` script and root CI workflow for install, lint, typecheck, and build with `learning-ai-agent` as the working directory.
- Fixed scaffold-default lint/build issues by replacing the Tailwind `require()` plugin import, excluding generated `.next` output from ESLint, pinning Turbopack root to the app directory, and removing the remote Google Font dependency for deterministic builds.
- Pinned core package versions used by the scaffold to avoid `latest` drift. Kept `eslint-config-next` at the starter-compatible pinned version after `16.2.6` exposed an ESLint `FlatCompat` circular config issue.
- Moved CI to repository root with `learning-ai-agent` as the working directory for GitHub Actions.
- The first scaffold command timed out, but the generated app files were present after the second run completed enough work. Dependencies were installed separately with `pnpm.cmd install`.

### File List

- `learning-ai-agent/.env.example`
- `.github/workflows/ci.yml`
- `.gitignore`
- `learning-ai-agent/app/globals.css`
- `learning-ai-agent/app/layout.tsx`
- `learning-ai-agent/app/page.tsx`
- `learning-ai-agent/app/auth/**`
- `learning-ai-agent/app/protected/**`
- `learning-ai-agent/components/**`
- `learning-ai-agent/components.json`
- `learning-ai-agent/content/.gitkeep`
- `learning-ai-agent/docs/source-corpus/.gitkeep`
- `learning-ai-agent/eslint.config.mjs`
- `learning-ai-agent/lib/**`
- `learning-ai-agent/next.config.ts`
- `learning-ai-agent/package.json`
- `learning-ai-agent/pnpm-lock.yaml`
- `learning-ai-agent/postcss.config.mjs`
- `learning-ai-agent/proxy.ts`
- `learning-ai-agent/scripts/.gitkeep`
- `learning-ai-agent/supabase/.gitkeep`
- `learning-ai-agent/tailwind.config.ts`
- `learning-ai-agent/tests/.gitkeep`
- `learning-ai-agent/tsconfig.json`
- `learning-ai-agent/types/.gitkeep`
- `_bmad-output/implementation-artifacts/1-1-scaffold-the-pilot-web-app-foundation.md`
- `_bmad-output/implementation-artifacts/sprint-status.yaml`

## Change Log

| Date | Version | Description | Author |
| --- | --- | --- | --- |
| 2026-05-12 | 0.1 | Initial implementation-ready story created from Epic 1 Story 1.1. | Codex |
| 2026-05-12 | 1.0 | Implemented scaffold foundation and moved story to review. | Codex |
| 2026-05-12 | 1.1 | Addressed review findings, configured root GitHub CI, and marked story done. | Codex |
