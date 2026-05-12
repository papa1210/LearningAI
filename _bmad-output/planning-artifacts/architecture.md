---
stepsCompleted:
  - 1
  - 2
  - 3
  - 4
  - 5
  - 6
  - 7
  - 8
inputDocuments:
  - "_bmad-output/planning-artifacts/prd.md"
  - "_bmad-output/planning-artifacts/ux-design-specification.md"
  - "_bmad-output/planning-artifacts/product-brief-Learning AI Agent.md"
  - "_bmad-output/planning-artifacts/product-brief-Learning AI Agent-distillate.md"
workflowType: "architecture"
lastStep: 8
status: "complete"
completedAt: "2026-05-11"
project_name: "Learning AI Agent"
user_name: "Huu Tung"
date: "2026-05-11"
---

# Architecture Decision Document

_This document builds collaboratively through step-by-step discovery. Sections are appended as we work through each architectural decision together._

## Project Context Analysis

### Requirements Overview

**Functional Requirements:**

The PRD defines 62 functional requirements across these capability areas:

- Learner onboarding and profile context.
- Guided curriculum and progress tracking.
- AI tutor and document-grounded Q&A.
- Controlled document and learning resource management.
- Notebook-guided exercises.
- Petrobras 3W capstone prototype workflow.
- Bilingual learning support.
- Pilot, cohort, and feedback review.
- Safety, scope, and interpretation guardrails.

Architecturally, the MVP is a full-stack web application with separate but connected learner and product-owner surfaces. The core system must manage curriculum structure, learner progress, capstone state, controlled document indexing, tutor conversations, source-aware answers, feedback signals, and pilot reporting.

**Non-Functional Requirements:**

Key NFRs that will shape architecture:

- Dashboard, lesson navigation, progress updates, and checklist interactions should complete within approximately 2 seconds under pilot load.
- Tutor chat must show immediate loading/streaming state, while allowing slower document-grounded responses.
- Learner progress, capstone checklist state, feedback, tutor history, and artifact summaries must persist reliably.
- Learner and product-owner capabilities must be separated.
- Controlled reference documents must not be exposed beyond intended tutor/learner use.
- Tutor answers should be grounded in the controlled indexed `docs` corpus and acknowledge unsupported answers.
- MVP must avoid live SCADA, historian, production database, sensor-stream, and model-deployment integrations.
- MVP must support desktop-first responsive UX with accessible keyboard flows and clear state labeling.

**Scale & Complexity:**

- Primary domain: full-stack web application with AI/RAG, learning workflow, and pilot reporting.
- Complexity level: medium-high.
- Initial scale: 5-10 pilot learners, designed with a path to small cohorts.
- Estimated architectural components: learner web app, owner review surface, application backend, database/persistence layer, controlled document ingestion/indexing pipeline, retrieval layer, AI tutor/orchestration service, curriculum/content store, notebook guidance/link management, feedback/reporting module, authentication/access control.

The project is not real-time industrial software. Its complexity comes from combining guided learning state, document-grounded AI behavior, bilingual UX, capstone workflow, and safe domain-specific interpretation.

### Technical Constraints & Dependencies

Known constraints and dependencies:

- Must use controlled indexing of the existing `docs` corpus for MVP tutor grounding.
- Must preserve source/context cues for document-grounded tutor answers where possible.
- Must support Vietnamese-English interaction while preserving English technical terminology.
- Must support notebook-guided exercises without building a full in-browser notebook runtime.
- Must use Petrobras 3W as the default capstone dataset path.
- Must keep arbitrary user document upload and user well-data upload outside required MVP learner flow.
- Must keep production monitoring, live industrial integration, and automated model deployment out of MVP.
- UX direction expects a desktop-first app shell with sidebar, main workspace, and right-side contextual panel.
- Design system direction expects Tailwind CSS and shadcn/ui-style components.

### Cross-Cutting Concerns Identified

- Authentication and role separation for learner vs product owner.
- Progress persistence across lessons, exercises, capstone milestones, and artifact summaries.
- Source-grounded AI tutor behavior and hallucination mitigation.
- Controlled document corpus indexing, versioning, and retrieval.
- Bilingual content handling and terminology preservation.
- Safety guardrails preventing operational misuse of prototype outputs.
- Accessibility and responsive behavior across desktop, tablet, and limited mobile use cases.
- Auditability/reviewability of tutor feedback, learner blockers, and capstone submissions.
- Maintainable curriculum/content structure so modules, exercises, glossary terms, and corpus metadata can evolve.

## Starter Template Evaluation

### Primary Technology Domain

The primary technology domain is a full-stack web application with AI/RAG capabilities, controlled document indexing, learner progress persistence, and pilot reporting.

The architecture should support:

- Desktop-first learner web app.
- Product owner review surface.
- Authentication and role separation.
- Persistent curriculum, learner progress, tutor history, feedback, and capstone artifact summaries.
- Controlled `docs` corpus indexing and retrieval.
- AI tutor orchestration with source-aware responses.
- Tailwind CSS and shadcn/ui-style component implementation.

### Starter Options Considered

#### Option 1: Next.js default starter

Next.js `create-next-app` provides TypeScript, Tailwind CSS, App Router, linting, Turbopack, and modern React defaults. This is a strong base for the learner UI and app shell, but it does not provide database, authentication, or document/RAG infrastructure.

#### Option 2: Next.js + Supabase starter

The Supabase `with-supabase` starter provides a Next.js app preconfigured with cookie-based auth, TypeScript, and Tailwind CSS. Supabase also provides Postgres, Auth, Row Level Security, and pgvector support for semantic search/RAG.

This aligns well with MVP needs: pilot users, role separation, learner progress persistence, controlled corpus indexing, and vector retrieval.

#### Option 3: Create T3 App

Create T3 App offers a type-safe full-stack setup with Next.js, TypeScript, Tailwind, tRPC, Auth, and database options. It is strong for end-to-end type safety, but the MVP does not require tRPC complexity up front, and Supabase better matches auth/database/vector requirements in one platform.

### Selected Starter: Next.js + Supabase Starter

**Rationale for Selection:**

Use the Supabase Next.js starter as the implementation foundation, then add shadcn/ui components.

This starter gives the project a practical full-stack base without overbuilding. It supports the MVP's highest-risk architecture needs: authenticated pilot access, learner/product-owner separation, persistent state, controlled document indexing, and RAG retrieval with Postgres/pgvector.

**Initialization Command:**

```bash
pnpm create next-app --example with-supabase learning-ai-agent
cd learning-ai-agent
pnpm dlx shadcn@latest init
```

**Architectural Decisions Provided by Starter:**

**Language & Runtime:**

- TypeScript.
- Next.js App Router.
- React Server Components where appropriate.
- Node.js-compatible full-stack application runtime.

**Styling Solution:**

- Tailwind CSS from the starter.
- shadcn/ui initialized after project creation.
- Component styling remains editable in the local codebase.

**Backend & Persistence:**

- Supabase Auth for pilot user authentication.
- Supabase Postgres for learner progress, curriculum metadata, tutor history, feedback, and capstone artifacts.
- Supabase Row Level Security for learner/product-owner access boundaries.
- Supabase pgvector for controlled `docs` corpus embeddings and retrieval.

**Build Tooling:**

- Next.js build pipeline.
- App Router file-based routing.
- Turbopack/dev-server defaults from current Next.js setup.

**Testing Framework:**

- Starter does not fully decide testing strategy. Architecture should add test tooling later for unit, integration, accessibility, and AI/RAG behavior checks.

**Code Organization:**

- App routes under the Next.js App Router.
- Server-side data access through Supabase server clients.
- UI components under a shared component structure.
- Custom learning/tutor/capstone components layered on shadcn/ui primitives.

**Development Experience:**

- Fast local development using Next.js.
- TypeScript-first implementation.
- Tailwind + shadcn/ui for rapid, consistent UI.
- Supabase local/hosted development path for database, auth, and vector retrieval.

**Note:** Project initialization using this command should be the first implementation story.

## Core Architectural Decisions

### Decision Priority Analysis

**Critical Decisions (Block Implementation):**

- Use Supabase Postgres as the system of record.
- Use Supabase Auth with role-based access for learner and product owner.
- Use controlled `docs` corpus indexing only for MVP RAG.
- Use Next.js App Router route handlers/server actions for backend application logic.
- Use source-aware tutor responses with unsupported-answer fallback.

**Important Decisions (Shape Architecture):**

- Use shadcn/ui + Tailwind for the app shell and learning workspace.
- Use server-first data fetching, with client state only for interactive workspace controls.
- Use Vitest for unit/integration tests and Playwright for end-to-end UX checks.
- Use Vercel + Supabase hosted deployment for the MVP pilot unless self-hosting becomes required.

**Deferred Decisions (Post-MVP):**

- Arbitrary learner document upload.
- Live SCADA/historian/production data integrations.
- Automated model deployment or online anomaly detection service.
- Full in-browser notebook runtime.

### Data Architecture

- Database: Supabase Postgres.
- Vector retrieval: Supabase pgvector for controlled `docs` chunks.
- Data model: normalized relational tables for users, roles, curriculum modules, lessons, progress, tutor conversations, feedback, capstone artifacts, document chunks, embeddings, and retrieval metadata.
- Validation: Zod schemas at route/server boundaries.
- Migrations: Supabase migrations checked into repo.
- Caching: rely on Next.js request/data caching only for stable curriculum metadata; avoid caching learner-specific tutor/progress writes.

### Authentication & Security

- Authentication: Supabase Auth using cookie-based Next.js integration.
- Authorization: Supabase RLS plus app-level role checks.
- Roles: `learner`, `product_owner`, optional future `admin`.
- Secrets: server-only environment variables for service-role operations and AI provider keys.
- API security: no client access to service role keys, embedding jobs, or unrestricted corpus records.

### API & Communication Patterns

- Primary API pattern: Next.js route handlers/server actions.
- RAG orchestration: server-side tutor endpoint retrieves documents, builds grounded prompt context, calls LLM provider, and stores conversation metadata.
- Error handling: typed error envelopes for UI-visible failures.
- Rate limiting: lightweight per-user tutor request limits for pilot use.
- API documentation: document internal endpoints in architecture/story specs rather than public OpenAPI for MVP.

### Frontend Architecture

- Framework: Next.js 16.2 App Router with React 19.2.
- UI: Tailwind CSS and shadcn/ui.
- App shell: desktop-first three-zone learning workspace: sidebar, lesson/notebook workspace, contextual tutor panel.
- State: URL state for navigation, server state from Supabase, local client state for active lesson tabs, chat input, checklist controls, and notebook guidance.
- Accessibility: keyboard navigable workspace, visible focus states, clear loading/error/empty states.

### Infrastructure & Deployment

- Hosting: Vercel for Next.js MVP, Supabase hosted project for Auth/Postgres/pgvector.
- Package manager: pnpm.
- Testing: Vitest 4.1.5 stable for unit/integration; Playwright 1.59.1 for E2E.
- CI/CD: GitHub Actions or Vercel checks running lint, typecheck, tests, and build.
- Monitoring: Vercel logs plus Supabase logs for MVP; structured app logs for tutor failures and indexing jobs.

### Decision Impact Analysis

**Implementation Sequence:**

1. Scaffold Next.js + Supabase starter.
2. Add shadcn/ui and app shell layout.
3. Define Supabase schema, RLS, and seed curriculum.
4. Build controlled docs ingestion and pgvector retrieval.
5. Build learner progress and lesson workspace.
6. Build tutor endpoint and contextual tutor panel.
7. Build capstone workflow around Petrobras 3W.
8. Build product-owner pilot review dashboard.
9. Add tests, accessibility checks, and deployment pipeline.

**Cross-Component Dependencies:**

- Tutor quality depends on controlled corpus ingestion and retrieval metadata.
- Product-owner review depends on progress, feedback, tutor history, and capstone artifact persistence.
- Lesson UX depends on curriculum schema and progress events.
- Security depends on both Supabase RLS and server-only route enforcement.

## Implementation Patterns & Consistency Rules

### Pattern Categories Defined

**Critical Conflict Points Identified:**
Eight areas need explicit consistency rules: database naming, route naming, component organization, API response shape, validation, error handling, loading states, and RAG/tutor metadata.

### Naming Patterns

**Database Naming Conventions:**

- Use `snake_case` for tables and columns.
- Use plural table names: `profiles`, `learning_modules`, `lessons`, `lesson_progress`, `tutor_conversations`, `tutor_messages`, `document_chunks`, `capstone_artifacts`.
- Use `id` as primary key column.
- Use `{entity}_id` for foreign keys, for example `user_id`, `lesson_id`, `module_id`.
- Use timestamp columns `created_at`, `updated_at`, and domain timestamps like `completed_at`.

**API Naming Conventions:**

- Use lowercase kebab-case route segments.
- Use plural resource paths: `/api/lessons`, `/api/progress`, `/api/tutor/messages`.
- Use camelCase for JSON request/response fields.
- Use query params in camelCase, for example `moduleId`, `lessonId`, `capstoneId`.

**Code Naming Conventions:**

- React components: `PascalCase`, for example `LessonWorkspace`, `TutorPanel`.
- Component files: `PascalCase.tsx` for exported UI components.
- Hooks: `useCamelCase`, for example `useLessonProgress`.
- Utilities/services: `camelCase.ts`, for example `formatProgress.ts`, `retrieveContext.ts`.

### Structure Patterns

**Project Organization:**

- Use Next.js App Router under `app/`.
- Use `components/ui/` for shadcn/ui primitives.
- Use `components/learning/`, `components/tutor/`, `components/capstone/`, and `components/owner/` for feature UI.
- Use `lib/supabase/` for Supabase clients.
- Use `lib/db/` for typed data access helpers.
- Use `lib/ai/` for tutor orchestration, prompt building, retrieval, and guardrails.
- Use `lib/validation/` for Zod schemas.
- Use `supabase/migrations/` for database migrations.
- Use `content/` or `curriculum/` for seed curriculum definitions.
- Use `tests/` for cross-feature tests; colocate small component tests only when tightly coupled.

**File Structure Patterns:**

- Route handlers live in `app/api/**/route.ts`.
- Server actions live near their feature route or in `lib/actions/` when shared.
- Shared types live in `types/`.
- Static assets live in `public/`.
- Notebook guide metadata lives with curriculum/capstone content, not inside UI components.

### Format Patterns

**API Response Formats:**

- Successful responses use:
  `{ "data": ..., "error": null }`
- Failed responses use:
  `{ "data": null, "error": { "code": "...", "message": "...", "details": ... } }`
- Use stable error codes such as `UNAUTHORIZED`, `FORBIDDEN`, `VALIDATION_ERROR`, `NOT_FOUND`, `TUTOR_UNSUPPORTED`, `RAG_CONTEXT_EMPTY`.

**Data Exchange Formats:**

- JSON uses camelCase.
- Database uses snake_case.
- Dates are ISO 8601 strings in API responses.
- Boolean fields use true/false.
- Missing optional values use `null`, not empty strings.

### Communication Patterns

**Event System Patterns:**

- MVP does not need a separate event bus.
- Use explicit persisted records for important user actions: lesson progress, tutor message, feedback, capstone artifact.
- If domain events are introduced later, use dot-case names such as `lesson.completed`, `tutor.feedback_submitted`, `capstone.artifact_uploaded`.

**State Management Patterns:**

- Prefer server-rendered data and Supabase-backed persistence.
- Use URL state for active module, lesson, and workspace tab.
- Use local React state for temporary UI controls, chat draft text, open panels, and loading indicators.
- Do not introduce global state management unless multiple distant components need live shared client state.

### Process Patterns

**Error Handling Patterns:**

- Validate all incoming route/action payloads with Zod.
- Log technical detail server-side; show learner-safe messages in UI.
- Tutor failures must preserve the learner's draft and show retry affordance.
- Unsupported tutor answers should say the controlled corpus does not contain enough evidence.

**Loading State Patterns:**

- Use explicit loading states for tutor responses, progress saves, capstone artifact saves, and owner dashboard filters.
- Never block the whole workspace for a panel-level action.
- Tutor panel should show streaming/loading state independently from lesson content.
- Progress save should use optimistic UI only when rollback is implemented.

### Enforcement Guidelines

**All AI Agents MUST:**

- Follow database `snake_case` and API JSON `camelCase`.
- Use the shared response envelope for app APIs.
- Put feature UI in the correct feature component folder.
- Keep Supabase service-role operations server-only.
- Ground tutor answers in retrieved document chunks and store citation metadata.
- Avoid adding MVP-excluded flows: arbitrary upload, live SCADA integration, production deployment of anomaly models.

**Pattern Enforcement:**

- TypeScript, linting, and tests should catch naming/type drift.
- PR/story review should check route names, response format, RLS usage, and file placement.
- Any pattern change must update this architecture document before implementation continues.

### Pattern Examples

**Good Examples:**

- Table: `lesson_progress`
- Column: `completed_at`
- API field: `lessonId`
- Route: `/api/tutor/messages`
- Component: `components/tutor/TutorPanel.tsx`
- Error code: `RAG_CONTEXT_EMPTY`

**Anti-Patterns:**

- Mixing `userId` columns into database tables.
- Returning raw Supabase errors directly to the learner UI.
- Creating feature components inside `components/ui/`.
- Calling the AI provider directly from client components.
- Storing tutor source citations only in rendered text instead of structured metadata.

## Project Structure & Boundaries

### Complete Project Directory Structure

```text
learning-ai-agent/
├── README.md
├── package.json
├── pnpm-lock.yaml
├── next.config.ts
├── tsconfig.json
├── components.json
├── eslint.config.mjs
├── postcss.config.mjs
├── middleware.ts
├── .env.example
├── .gitignore
├── .github/
│   └── workflows/
│       └── ci.yml
├── app/
│   ├── globals.css
│   ├── layout.tsx
│   ├── page.tsx
│   ├── auth/
│   ├── learn/
│   │   ├── page.tsx
│   │   └── [moduleSlug]/[lessonSlug]/page.tsx
│   ├── capstone/
│   │   └── page.tsx
│   ├── owner/
│   │   └── page.tsx
│   └── api/
│       ├── progress/route.ts
│       ├── tutor/messages/route.ts
│       ├── feedback/route.ts
│       ├── capstone/artifacts/route.ts
│       └── owner/pilot-summary/route.ts
├── components/
│   ├── ui/
│   ├── layout/
│   ├── learning/
│   ├── tutor/
│   ├── capstone/
│   └── owner/
├── content/
│   ├── curriculum/
│   ├── notebooks/
│   └── glossary/
├── docs/
│   └── source-corpus/
├── lib/
│   ├── actions/
│   ├── ai/
│   │   ├── buildTutorPrompt.ts
│   │   ├── retrieveContext.ts
│   │   ├── tutorGuardrails.ts
│   │   └── tutorService.ts
│   ├── db/
│   ├── supabase/
│   ├── validation/
│   ├── apiResponse.ts
│   └── utils.ts
├── scripts/
│   ├── ingestDocs.ts
│   └── seedCurriculum.ts
├── supabase/
│   ├── migrations/
│   └── seed.sql
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── e2e/
│   └── fixtures/
├── types/
└── public/
    └── assets/
```

### Architectural Boundaries

**API Boundaries:**

- `app/api/progress` owns lesson and checklist progress writes.
- `app/api/tutor/messages` owns RAG retrieval, tutor calls, and tutor message persistence.
- `app/api/capstone/artifacts` owns Petrobras 3W capstone artifact summaries.
- `app/api/owner/pilot-summary` exposes product-owner review data only.
- Client components never call Supabase service-role operations or AI providers directly.

**Component Boundaries:**

- `components/ui/` contains only shadcn/ui primitives.
- `components/learning/` owns module map, lesson workspace, notebook handoff, and progress controls.
- `components/tutor/` owns the contextual tutor panel and message UI.
- `components/capstone/` owns capstone progress rail and artifact builder.
- `components/owner/` owns pilot review tables and cohort summary panels.

**Service Boundaries:**

- `lib/db/` wraps typed Supabase data access.
- `lib/ai/` owns retrieval, prompt construction, tutor guardrails, and tutor orchestration.
- `lib/validation/` owns Zod schemas shared by routes/actions.
- `scripts/` owns offline ingestion/seeding jobs.

**Data Boundaries:**

- Supabase Postgres is the source of truth.
- `content/` holds seedable curriculum and notebook metadata.
- `docs/source-corpus/` is the controlled MVP document corpus.
- `document_chunks` and embedding metadata are written only by ingestion jobs.

### Requirements to Structure Mapping

**Learner Onboarding and Profile Context:**

- `app/auth/`
- `middleware.ts`
- `lib/supabase/`
- `components/layout/`

**Guided Curriculum and Progress Tracking:**

- `app/learn/`
- `components/learning/`
- `content/curriculum/`
- `app/api/progress/route.ts`

**AI Tutor and Document-Grounded Q&A:**

- `components/tutor/`
- `app/api/tutor/messages/route.ts`
- `lib/ai/`
- `docs/source-corpus/`
- `scripts/ingestDocs.ts`

**Notebook-Guided Exercises:**

- `content/notebooks/`
- `components/learning/NotebookHandoffPanel.tsx`
- `app/learn/[moduleSlug]/[lessonSlug]/page.tsx`

**Petrobras 3W Capstone Prototype Workflow:**

- `app/capstone/`
- `components/capstone/`
- `app/api/capstone/artifacts/route.ts`

**Pilot, Cohort, and Feedback Review:**

- `app/owner/`
- `components/owner/`
- `app/api/feedback/route.ts`
- `app/api/owner/pilot-summary/route.ts`

### Integration Points

**Internal Communication:**

- Pages fetch server data through Supabase server clients.
- Client components submit mutations through route handlers or server actions.
- Tutor panel sends learner context to `/api/tutor/messages`.

**External Integrations:**

- Supabase Auth, Postgres, RLS, and pgvector.
- AI provider for tutor completion and embeddings.
- Vercel deployment and runtime logs.

**Data Flow:**

1. `docs/source-corpus/` is chunked by `scripts/ingestDocs.ts`.
2. Chunks and embeddings are stored in Supabase.
3. Learner asks tutor from lesson/capstone context.
4. Tutor route retrieves relevant chunks, builds grounded prompt, calls AI provider, stores messages and citations.
5. Owner dashboard reads progress, feedback, tutor blockers, and capstone artifacts.

### File Organization Patterns

**Configuration Files:**

- Root config owns build, lint, TypeScript, Next.js, shadcn/ui, and CI.
- `.env.example` documents required Supabase and AI provider variables.

**Source Organization:**

- Route-level UX lives in `app/`.
- Reusable feature UI lives in `components/`.
- Domain logic lives in `lib/`.
- Seed learning content lives in `content/`.

**Test Organization:**

- Unit tests in `tests/unit/`.
- API/RAG/data tests in `tests/integration/`.
- Learner and owner flows in `tests/e2e/`.
- Shared test data in `tests/fixtures/`.

**Asset Organization:**

- Static UI assets live in `public/assets/`.
- Learning source documents remain in `docs/source-corpus/`.
- Notebook metadata lives in `content/notebooks/`.

### Development Workflow Integration

**Development Server Structure:**

- Next.js serves learner, tutor, capstone, owner, and API routes in one app.
- Supabase local or hosted project provides auth, database, and vector search.

**Build Process Structure:**

- TypeScript validates app, components, lib, scripts, and tests.
- CI runs lint, typecheck, Vitest, Playwright smoke flows, and Next.js build.

**Deployment Structure:**

- Vercel deploys the Next.js app.
- Supabase migrations define database structure.
- Environment variables bind deployed app to Supabase and AI provider.

## Architecture Validation Results

### Coherence Validation

**Decision Compatibility:**
The selected stack is coherent: Next.js App Router, React, Tailwind, shadcn/ui, Supabase Auth/Postgres/RLS/pgvector, Vitest, Playwright, and Vercel fit the MVP scope. The architecture avoids unnecessary service separation while preserving clear server-only boundaries for AI and privileged data access.

**Pattern Consistency:**
The implementation patterns support the architectural decisions. Database `snake_case`, API JSON `camelCase`, feature folders, shared response envelopes, and server-only AI/RAG access are consistent with a Next.js + Supabase full-stack app.

**Structure Alignment:**
The project structure supports all major product surfaces: learner workspace, tutor panel, capstone workflow, owner dashboard, controlled document ingestion, curriculum seeding, tests, and deployment.

### Requirements Coverage Validation

**Feature Coverage:**
All PRD feature categories are mapped:

- Onboarding and profile context: `auth`, `middleware`, `profiles`.
- Guided learning: `app/learn`, `components/learning`, `content/curriculum`.
- AI tutor and RAG: `components/tutor`, `app/api/tutor/messages`, `lib/ai`, `scripts/ingestDocs`.
- Learning resources: `docs/source-corpus`, `document_chunks`.
- Notebook-guided exercises: `content/notebooks`, notebook handoff UI.
- Petrobras 3W capstone: `app/capstone`, `components/capstone`.
- Bilingual support: app/UI/content/tutor response patterns.
- Pilot review: `app/owner`, `components/owner`, owner APIs.
- Safety guardrails: `lib/ai/tutorGuardrails.ts`, server-only tutor orchestration.

**Functional Requirements Coverage:**
The architecture supports all functional requirement categories from the PRD. No required MVP capability lacks a structural home.

**Non-Functional Requirements Coverage:**
Performance, security, reliability, accessibility, AI grounding, maintainability, scalability, and integration constraints are addressed through server-first rendering, Supabase RLS, controlled corpus retrieval, typed validation, focused MVP boundaries, and test layers.

### Implementation Readiness Validation

**Decision Completeness:**
Critical technology choices and architectural decisions are documented with current verified versions where applicable.

**Structure Completeness:**
The project tree is specific enough for AI agents to start implementation without inventing new top-level architecture.

**Pattern Completeness:**
Naming, structure, response formats, state handling, errors, loading states, and AI/RAG boundaries are defined.

### Gap Analysis Results

**Critical Gaps:**
None.

**Important Gaps:**
None blocking implementation.

**Minor Gaps:**

- Confirm the exact controlled corpus folder before implementation. The architecture uses `docs/source-corpus/`; existing project documentation also lives under planning artifact folders, so ingestion stories should avoid indexing planning artifacts accidentally.
- The exact AI provider/model choice remains an implementation-time environment decision, though the orchestration boundary is defined.

### Validation Issues Addressed

The only issue identified is corpus folder clarity. Resolution: keep controlled corpus ingestion explicit and require the ingestion story to whitelist the source folder and file types.

### Architecture Completeness Checklist

**Requirements Analysis**

- [x] Project context thoroughly analyzed
- [x] Scale and complexity assessed
- [x] Technical constraints identified
- [x] Cross-cutting concerns mapped

**Architectural Decisions**

- [x] Critical decisions documented with versions
- [x] Technology stack fully specified
- [x] Integration patterns defined
- [x] Performance considerations addressed

**Implementation Patterns**

- [x] Naming conventions established
- [x] Structure patterns defined
- [x] Communication patterns specified
- [x] Process patterns documented

**Project Structure**

- [x] Complete directory structure defined
- [x] Component boundaries established
- [x] Integration points mapped
- [x] Requirements to structure mapping complete

### Architecture Readiness Assessment

**Overall Status:** READY FOR IMPLEMENTATION

**Confidence Level:** high

**Key Strengths:**

- Strong alignment between PRD, UX, and architecture.
- Clear MVP boundaries.
- Practical full-stack stack with auth, persistence, and vector search covered.
- Good separation between learner UX, tutor orchestration, document ingestion, and owner review.
- Explicit consistency rules for future AI agents.

**Areas for Future Enhancement:**

- Arbitrary document upload.
- User well-data upload.
- Live industrial integrations.
- Full notebook runtime.
- Production-grade anomaly model deployment pipeline.

### Implementation Handoff

**AI Agent Guidelines:**

- Follow all architectural decisions exactly as documented.
- Use implementation patterns consistently across all components.
- Respect project structure and boundaries.
- Keep AI provider calls and service-role operations server-only.
- Do not index arbitrary files; use the controlled corpus folder only.

**First Implementation Priority:**
Scaffold the selected starter:

```bash
pnpm create next-app --example with-supabase learning-ai-agent
cd learning-ai-agent
pnpm dlx shadcn@latest init
```
