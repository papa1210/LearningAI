---
stepsCompleted:
  - 1
  - 2
  - 3
  - 4
inputDocuments:
  - "_bmad-output/planning-artifacts/prd.md"
  - "_bmad-output/planning-artifacts/architecture.md"
  - "_bmad-output/planning-artifacts/ux-design-specification.md"
  - "_bmad-output/planning-artifacts/product-brief-Learning AI Agent.md"
  - "_bmad-output/planning-artifacts/product-brief-Learning AI Agent-distillate.md"
  - "_bmad-output/planning-artifacts/ux-design-directions.html"
workflowType: "epics-and-stories"
lastStep: 4
status: "complete"
completedAt: "2026-05-11"
project_name: "Learning AI Agent"
user_name: "Huu Tung"
date: "2026-05-11"
---

# Learning AI Agent - Epic Breakdown

## Overview

This document provides the complete epic and story breakdown for Learning AI Agent, decomposing the requirements from the PRD, UX Design, Architecture, product brief, and UX direction artifacts into implementable stories.

## Requirements Inventory

### Functional Requirements

FR1: Learners can start the MVP learning experience as a pilot participant.

FR2: Learners can identify their background as petroleum/operations engineer, Python-capable data analyst, or other relevant professional profile.

FR3: Learners can select a preferred interaction language for the UI and tutor experience.

FR4: Learners can view the purpose, boundaries, and expected outcome of the MVP before beginning the learning path.

FR5: Learners can see that the target outcome is a prototype anomaly detector for production well time-series data.

FR6: Learners can view a guided curriculum from time-series fundamentals through anomaly detection prototype completion.

FR7: Learners can view modules, lessons, exercises, and capstone tasks in a structured sequence.

FR8: Learners can track completion status for lessons, exercises, and capstone tasks.

FR9: Learners can resume from their last known learning position.

FR10: Learners can distinguish required MVP learning steps from optional enrichment content.

FR11: Learners can access explanations that connect ML concepts to production well and sensor-data contexts.

FR12: Learners can receive prompts that require them to interpret model outputs in operational language.

FR13: Learners can view prerequisite expectations for each module or exercise.

FR14: Learners can understand why each module is required for the final capstone prototype.

FR15: Learners can ask the AI tutor questions during lessons, exercises, and capstone work.

FR16: Learners can ask questions in Vietnamese or English.

FR17: The AI tutor can answer using controlled indexed reference materials from the existing `docs` corpus.

FR18: The AI tutor can reference source materials when answering document-grounded questions.

FR19: The AI tutor can acknowledge when available materials do not support a requested answer.

FR20: The AI tutor can use the learner's current module, exercise, or capstone context when providing help.

FR21: The AI tutor can explain anomaly detection concepts while preserving standard English technical terminology.

FR22: The AI tutor can provide troubleshooting guidance for common learning blockers.

FR23: The AI tutor can reinforce that prototype outputs require expert validation and are not operational instructions.

FR24: Learners can rate or flag AI tutor responses for usefulness, clarity, or suspected unsupported claims.

FR25: Product owners can review tutor feedback signals to identify grounding, clarity, or curriculum gaps.

FR26: The system can index a controlled set of reference documents from the existing `docs` corpus for tutor grounding.

FR27: Learners can see the controlled reference corpus used for tutor grounding and can identify when a tutor answer is based on that corpus.

FR28: Learners can access curated learning resources associated with each module.

FR29: Product owners can update the controlled reference corpus outside the learner-facing flow.

FR30: The system can distinguish curriculum content from reference documents used for tutor grounding.

FR31: Learners can access notebook-guided exercises from relevant curriculum modules.

FR32: Learners can see setup instructions for each notebook-guided exercise.

FR33: Learners can see expected checkpoints for exercise completion.

FR34: Learners can mark notebook-guided exercises as complete.

FR35: Learners can access troubleshooting guidance for notebook setup, dataset loading, model execution, and metric interpretation.

FR36: Learners can connect each exercise to the concept or prototype capability it supports.

FR37: Learners can access Petrobras 3W as the default capstone dataset path.

FR38: Learners can follow a capstone checklist for data preparation, model training, anomaly scoring, visualization, evaluation, interpretation, and limitations.

FR39: Learners can compare at least two anomaly detection methods within the capstone workflow.

FR40: Learners can document threshold choices, evaluation metrics, and tradeoffs.

FR41: Learners can document observed limitations such as noisy sensors, missing labels, class imbalance, false positives, missed detections, and concept drift.

FR42: Learners can record a final capstone interpretation that explains what the prototype shows and what it does not prove.

FR43: Learners can see capstone completion status separately from lesson completion status.

FR44: Learners can record or submit a final capstone artifact summary that includes model methods, results, interpretation, and limitations.

FR45: Product owners can review submitted capstone artifact summaries for pilot validation.

FR46: Learners can use Vietnamese and English across the learning experience.

FR47: The system can preserve English technical terms while providing Vietnamese explanations.

FR48: Learners can switch or mix Vietnamese and English in tutor interactions.

FR49: Curriculum content can include bilingual terminology support for key AI/ML and petroleum-domain terms.

FR50: The product can support bilingual content presentation without requiring separate learning paths.

FR51: Product owners can view pilot learner progress across modules, exercises, and capstone completion.

FR52: Product owners can identify where learners commonly stall or drop off.

FR53: Product owners can review pilot-level capstone completion signals.

FR54: Learners can provide feedback on confusion, tutor usefulness, curriculum usefulness, and capstone difficulty.

FR55: Product owners can review learner feedback to inform post-MVP investment decisions.

FR56: Product owners can distinguish MVP validation metrics from post-MVP growth ideas.

FR57: The system can distinguish learner capabilities from product owner pilot review capabilities.

FR58: Learners can see clear messaging that anomaly detection outputs are for learning and prototype development only.

FR59: The system can prevent MVP flows from implying real-time monitoring, production alarms, or operational decision authority.

FR60: The learning path can require learners to identify uncertainty and expert validation needs in capstone interpretation.

FR61: The system can present scope boundaries for excluded capabilities such as SCADA integration, historian integration, live production data, automated deployment, and production monitoring.

FR62: The product can keep arbitrary user document upload and user well-data upload outside the required MVP learner flow.

### NonFunctional Requirements

NFR1: Dashboard, lesson navigation, progress updates, and checklist interactions should complete within approximately 2 seconds under expected pilot load.

NFR2: Tutor chat should show an immediate loading or streaming state after the learner submits a question.

NFR3: Tutor responses may take longer than normal UI actions when document retrieval or reasoning is required, but the learner must receive clear feedback that the request is being processed.

NFR4: The web app should avoid heavy client-side dataset processing or model execution in MVP; notebook-guided computation should happen outside the core web UI.

NFR5: Progress and checklist updates should persist without requiring page reloads or repeated manual entry.

NFR6: Learner progress, profile information, tutor history, feedback, and capstone artifact summaries must be protected from unauthorized access.

NFR7: Product owner review capabilities must be separated from learner-facing capabilities.

NFR8: Controlled reference documents used for tutor grounding must not be exposed beyond intended learner/tutor use.

NFR9: The system must avoid sending or exposing sensitive internal documents beyond the configured tutor-grounding workflow.

NFR10: If deployed for an organizational pilot, access should be limited to authorized pilot users.

NFR11: The product must not require live production data, SCADA credentials, historian access, or operational system credentials.

NFR12: Learner progress, exercise completion, capstone checklist state, feedback, and capstone artifact summaries should be persisted reliably.

NFR13: A learner should be able to resume learning after browser refresh, logout/login, or short interruption without losing completed progress.

NFR14: Tutor failures should fail gracefully with a clear message and should not corrupt learner progress or capstone state.

NFR15: The system should preserve the distinction between completed, in-progress, and not-started learning items.

NFR16: The pilot owner should be able to review progress and completion signals without manual reconstruction from raw logs.

NFR17: Core learner flows should follow baseline WCAG-minded accessibility practices.

NFR18: The app should support keyboard navigation for module navigation, tutor chat, progress controls, and checklist controls.

NFR19: Interactive elements should have visible focus states and clear labels.

NFR20: The UI should not rely only on color to communicate progress, warnings, completion, or model interpretation status.

NFR21: Text contrast and typography should support bilingual Vietnamese-English content and technical terminology.

NFR22: Charts or visualizations referenced in learning exercises should include textual interpretation prompts.

NFR23: Tutor answers about reference materials should be grounded in the controlled indexed `docs` corpus when relevant.

NFR24: Tutor answers should cite or reference source materials when possible.

NFR25: The tutor should explicitly acknowledge when the available reference corpus does not support a requested answer.

NFR26: The tutor should preserve uncertainty when explaining anomaly detection results, model outputs, and operational interpretations.

NFR27: The tutor must not present prototype outputs as production alarms, safety recommendations, or operational instructions.

NFR28: Tutor responses should preserve standard English technical terminology while supporting Vietnamese explanations.

NFR29: Learners should be able to flag responses that appear unclear, unhelpful, or unsupported.

NFR30: Curriculum content, module metadata, exercise links, glossary terms, and reference corpus metadata should be structured so they can be updated without major application changes.

NFR31: The controlled `docs` corpus should be updateable by the product owner or maintainer through an agreed operational process.

NFR32: Functional areas should remain separable enough that post-MVP capabilities such as user document upload, hosted notebooks, or richer dashboards can be added without rewriting the core learning flow.

NFR33: The product should maintain clear separation between learner content, reference corpus content, tutor behavior rules, and pilot reporting data.

NFR34: MVP should support the initial pilot cohort of 5-10 learners.

NFR35: The system should be designed with a path to small cohort usage beyond the first pilot without changing the product model.

NFR36: The MVP does not need enterprise-scale multi-tenant architecture, but it should avoid assumptions that prevent future cohort or organization-level expansion.

NFR37: Tutor and document-grounding usage should be monitored enough to identify bottlenecks during the pilot.

NFR38: MVP integrations should be limited to controlled reference corpus indexing, notebook links or notebook guidance, and internal product data needed for progress tracking.

NFR39: MVP must not depend on live SCADA, historian, production databases, real-time sensor streams, or automated model deployment systems.

NFR40: Notebook-guided exercises should provide clear handoff between the web app and the external/local notebook environment.

### Additional Requirements

- Use the Supabase Next.js starter as the implementation foundation and initialize shadcn/ui after project creation.
- Epic 1 Story 1 should scaffold the app with `pnpm create next-app --example with-supabase learning-ai-agent`, then run `pnpm dlx shadcn@latest init`.
- Use TypeScript, Next.js App Router, React Server Components where appropriate, Tailwind CSS, and shadcn/ui.
- Use Supabase Auth for pilot authentication and cookie-based Next.js auth integration.
- Use Supabase Postgres as the system of record for learner profiles, progress, curriculum metadata, tutor history, feedback, capstone artifacts, document chunks, embeddings, and retrieval metadata.
- Use Supabase Row Level Security plus app-level role checks to separate learner and product owner capabilities.
- Use Supabase pgvector for controlled `docs` corpus embeddings and retrieval.
- Use route handlers/server actions for backend application logic.
- Validate route/action payloads with Zod schemas.
- Use normalized relational tables with `snake_case` names and API JSON with `camelCase` fields.
- Use shared API response envelopes: `{ data, error }`.
- Keep AI provider calls, embedding jobs, and Supabase service-role operations server-only.
- Implement controlled document ingestion with an explicit whitelist for corpus folder and file types; avoid indexing planning artifacts accidentally.
- Store source/citation metadata for tutor responses in structured form.
- Use Vercel for Next.js MVP deployment and Supabase hosted project for Auth/Postgres/pgvector unless deployment constraints change.
- Add Vitest for unit/integration tests and Playwright for E2E learner/owner flow checks.
- Configure CI to run lint, typecheck, tests, and Next.js build.
- Use `docs/source-corpus/` or an explicitly confirmed equivalent as the controlled MVP reference corpus folder.
- Preserve MVP exclusions: arbitrary document upload, user well-data upload, live SCADA/historian integration, automated model deployment, production monitoring, and full in-browser notebook runtime.

### UX Design Requirements

UX-DR1: Implement a desktop-first guided learning workspace with left sidebar navigation, central learning/work area, and right contextual tutor/capstone panel.

UX-DR2: Use Coursera-inspired module sequencing, progress visibility, and next-step clarity, adapted around a single Petrobras 3W anomaly detection prototype outcome.

UX-DR3: Make the next recommended action visible on the dashboard and within module/lesson contexts.

UX-DR4: Keep capstone progress visible across the learner experience as the destination of the learning path.

UX-DR5: Support three distinct progress layers: learning path progress, notebook exercise progress, and capstone prototype progress.

UX-DR6: Implement a profile/language onboarding flow that clarifies learner background, preferred language, MVP boundaries, and target outcome.

UX-DR7: Implement a Learning Step Card component with step title, type, rationale, required/optional indicator, progress state, and primary action.

UX-DR8: Implement a Module Map component showing module list, lesson/exercise count, completion state, current marker, prerequisite notes, and capstone connection.

UX-DR9: Implement a Context Tutor Panel component that shows current context, chat history, input area, source/context cues, response feedback controls, unsupported-answer state, generating state, and error state.

UX-DR10: Implement a Notebook Handoff Panel component with exercise objective, setup instructions, notebook open action, expected checkpoints, troubleshooting link, completion action, and return guidance.

UX-DR11: Implement a Capstone Progress Rail component with milestone list, per-milestone state, current milestone, artifact summary status, limitations reminders, and expert validation reminders.

UX-DR12: Implement an Artifact Summary Builder with sections for methods used, dataset/window notes, results summary, visualization notes, threshold/metric rationale, limitations, expert validation note, save draft, validation, and submit actions.

UX-DR13: Implement a Pilot Review Table for product owners with learner profile, module progress, exercise progress, capstone progress, tutor feedback count, blocker indicator, and artifact summary status.

UX-DR14: Implement source/context cue UI for tutor answers grounded in the controlled corpus.

UX-DR15: Implement tutor answer feedback controls for useful, unclear, and suspected unsupported responses.

UX-DR16: Provide consistent status labels: Not started, In progress, Complete, Blocked, Needs interpretation, Ready to submit, Submitted.

UX-DR17: Ensure progress, warning, completion, and interpretation states are communicated with text/icons and not color alone.

UX-DR18: Implement notebook recovery paths for setup blocked, checkpoint pending, checkpoint complete, dataset/model output confusion, and metric interpretation blockers.

UX-DR19: Implement capstone prompts that require learners to capture interpretation, limitations, threshold/metric rationale, and expert validation notes.

UX-DR20: Avoid production alarm/dashboard visual patterns; warning and uncertainty states must not look like operational alarm states.

UX-DR21: Use a calm professional visual system with neutral surfaces, restrained color, readable typography, stable spacing, and dense but not cluttered information layout.

UX-DR22: Use cards only for repeated items such as modules, exercises, and cohort rows; avoid nested cards and decorative page-section cards.

UX-DR23: Implement button hierarchy with one dominant primary action per main workspace region and action labels that describe outcomes.

UX-DR24: Implement focused lesson mode for long-form lessons and notebook handoff, with reduced navigation and a contextual progress rail.

UX-DR25: Implement responsive behavior: desktop three-region shell, tablet collapsed contextual panel as tabs/drawer/stacked region, mobile single-column reading/chat/progress view.

UX-DR26: Keep mobile scope explicit: reading, tutor chat, and progress review are supported; full notebook/capstone work may direct users to desktop/laptop.

UX-DR27: Implement baseline WCAG 2.1 AA-minded accessibility for core flows, including semantic landmarks, keyboard navigation, visible focus states, accessible labels, and associated validation messages.

UX-DR28: Ensure bilingual Vietnamese-English text and English technical terminology remain readable without overflow in headings, buttons, status labels, and tutor responses.

UX-DR29: Preserve user input during loading states, tutor failures, validation errors, and long operations.

UX-DR30: Provide loading, empty, and error states for dashboard/progress views, tutor responses, notebook links, failed saves, missing artifact fields, and owner dashboard filters.

UX-DR31: Implement product-owner review density from the selected UX direction, using compact summaries, cohort tables, blocker indicators, tutor feedback summaries, and capstone review signals.

UX-DR32: Implement contextual tutor split support from the selected UX direction so tutor help remains tied to active module, exercise, capstone step, or corpus context.

### FR Coverage Map

FR1: Epic 1 - Pilot access and learning experience start.

FR2: Epic 1 - Learner background profile setup.

FR3: Epic 1 - Preferred language selection.

FR4: Epic 1 - MVP purpose, boundaries, and expected outcome.

FR5: Epic 1 - Prototype anomaly detector outcome framing.

FR6: Epic 2 - Guided curriculum from time-series fundamentals to prototype completion.

FR7: Epic 2 - Structured modules, lessons, exercises, and capstone tasks.

FR8: Epic 2 - Lesson, exercise, and capstone progress tracking.

FR9: Epic 2 - Resume from last known learning position.

FR10: Epic 2 - Required versus optional learning steps.

FR11: Epic 2 - ML concepts connected to production well and sensor-data context.

FR12: Epic 2 - Operational interpretation prompts.

FR13: Epic 2 - Module and exercise prerequisites.

FR14: Epic 2 - Capstone relevance for each module.

FR15: Epic 3 - Tutor questions during lessons, exercises, and capstone.

FR16: Epic 3 - Tutor questions in Vietnamese or English.

FR17: Epic 3 - Tutor answers using controlled indexed reference materials.

FR18: Epic 3 - Source references for document-grounded answers.

FR19: Epic 3 - Unsupported-answer acknowledgement.

FR20: Epic 3 - Tutor use of current learning context.

FR21: Epic 3 - Technical terminology preservation in anomaly detection explanations.

FR22: Epic 3 - Troubleshooting guidance for common blockers.

FR23: Epic 3 - Prototype safety and expert-validation reinforcement.

FR24: Epic 3 - Learner rating and flagging of tutor responses.

FR25: Epic 3 - Product owner review of tutor feedback signals.

FR26: Epic 3 - Controlled reference document indexing.

FR27: Epic 3 - Learner visibility into grounding corpus and corpus-based answers.

FR28: Epic 2 - Curated learning resources by module.

FR29: Epic 3 - Product owner or maintainer update of controlled corpus outside learner flow.

FR30: Epic 3 - Distinction between curriculum content and grounding reference documents.

FR31: Epic 4 - Notebook-guided exercises from curriculum modules.

FR32: Epic 4 - Notebook setup instructions.

FR33: Epic 4 - Expected exercise checkpoints.

FR34: Epic 4 - Manual notebook exercise completion.

FR35: Epic 4 - Troubleshooting for notebook setup, dataset loading, model execution, and metrics.

FR36: Epic 4 - Exercise connection to concept or prototype capability.

FR37: Epic 5 - Petrobras 3W default capstone dataset path.

FR38: Epic 5 - Capstone checklist from data preparation through limitations.

FR39: Epic 5 - Comparison of at least two anomaly detection methods.

FR40: Epic 5 - Documentation of threshold choices, metrics, and tradeoffs.

FR41: Epic 5 - Documentation of noisy sensors, missing labels, class imbalance, false positives, missed detections, and concept drift.

FR42: Epic 5 - Final capstone interpretation of what prototype shows and does not prove.

FR43: Epic 5 - Separate capstone completion status.

FR44: Epic 5 - Final capstone artifact summary submission.

FR45: Epic 6 - Product owner review of submitted capstone summaries.

FR46: Epic 1 - Vietnamese and English learning experience support.

FR47: Epic 1 - English technical terms preserved with Vietnamese explanations.

FR48: Epic 3 - Mixed Vietnamese-English tutor interaction.

FR49: Epic 2 - Bilingual terminology support in curriculum.

FR50: Epic 1 - Bilingual content presentation without separate learning paths.

FR51: Epic 6 - Pilot learner progress review.

FR52: Epic 6 - Learner stall/drop-off identification.

FR53: Epic 6 - Pilot-level capstone completion signals.

FR54: Epic 6 - Learner feedback on confusion, tutor usefulness, curriculum usefulness, and capstone difficulty.

FR55: Epic 6 - Product owner review of learner feedback.

FR56: Epic 6 - MVP validation metrics distinguished from post-MVP ideas.

FR57: Epic 1 - Learner and product owner capability separation.

FR58: Epic 1 - Learning/prototype-only anomaly detection messaging.

FR59: Epic 1 - Prevention of real-time monitoring, production alarm, or operational decision implication.

FR60: Epic 2 - Required uncertainty and expert-validation identification in capstone interpretation.

FR61: Epic 1 - Scope boundaries for excluded industrial integrations and production capabilities.

FR62: Epic 1 - Arbitrary document upload and user well-data upload excluded from required MVP flow.

## Epic List

### Epic 1: Pilot Access, App Foundation, and Guided Workspace Shell

Learners and product owners can access the MVP through a secure pilot web app, complete profile/language setup, understand the learning outcome and safety boundaries, and land in a desktop-first guided workspace with clear navigation, status patterns, and responsive foundations.

**FRs covered:** FR1, FR2, FR3, FR4, FR5, FR46, FR47, FR50, FR57, FR58, FR59, FR61, FR62

### Epic 2: Guided Curriculum, Progress, and Bilingual Learning Path

Learners can follow a structured time-series and anomaly detection curriculum, see modules/lessons/exercises/capstone tasks in sequence, understand prerequisites and capstone relevance, track progress, resume where they left off, and use bilingual terminology support throughout the learning path.

**FRs covered:** FR6, FR7, FR8, FR9, FR10, FR11, FR12, FR13, FR14, FR28, FR49, FR60

### Epic 3: Controlled Corpus and Context-Aware AI Tutor

Learners can ask a bilingual AI tutor for help during lessons, exercises, and capstone work; the tutor uses current learning context, retrieves from a controlled indexed document corpus, provides source-aware answers, handles unsupported questions safely, and captures learner feedback for review.

**FRs covered:** FR15, FR16, FR17, FR18, FR19, FR20, FR21, FR22, FR23, FR24, FR25, FR26, FR27, FR29, FR30, FR48

### Epic 4: Notebook-Guided Exercises and Recovery Workflow

Learners can open notebook-guided exercises from the curriculum, follow setup instructions and expected checkpoints, mark completion, connect each exercise to prototype capability, and recover from notebook setup, dataset loading, model execution, or metric interpretation blockers.

**FRs covered:** FR31, FR32, FR33, FR34, FR35, FR36

### Epic 5: Petrobras 3W Capstone Prototype Workflow

Learners can complete the Petrobras 3W capstone workflow, follow a checklist for data preparation through interpretation, compare at least two anomaly detection methods, document threshold/metric tradeoffs and limitations, track capstone status separately, and submit a final artifact summary.

**FRs covered:** FR37, FR38, FR39, FR40, FR41, FR42, FR43, FR44

### Epic 6: Pilot Owner Review and MVP Validation Signals

Product owners can review pilot learner progress, capstone completion, tutor feedback, learner blockers, learner feedback, and submitted artifact summaries so they can evaluate MVP success and distinguish validation metrics from post-MVP investment ideas.

**FRs covered:** FR45, FR51, FR52, FR53, FR54, FR55, FR56

## Epic 1: Pilot Access, App Foundation, and Guided Workspace Shell

Learners and product owners can access the MVP through a secure pilot web app, complete profile/language setup, understand the learning outcome and safety boundaries, and land in a desktop-first guided workspace with clear navigation, status patterns, and responsive foundations.

### Story 1.1: Scaffold the Pilot Web App Foundation

As a product owner,
I want the selected Next.js + Supabase starter initialized with the project design system foundation,
So that all future learner, tutor, capstone, and owner features are built on the agreed architecture.

**Acceptance Criteria:**

**Given** the repository is ready for implementation
**When** the starter setup is completed
**Then** the app uses Next.js App Router, TypeScript, Tailwind CSS, Supabase integration, and shadcn/ui initialization
**And** the project includes the agreed top-level folders for `app`, `components`, `lib`, `content`, `docs/source-corpus`, `scripts`, `supabase`, `tests`, and `types`
**And** `.env.example` documents required Supabase and AI provider variables without real secrets
**And** lint, typecheck, and build commands are available through `package.json`

### Story 1.2: Implement Pilot Authentication and Role-Aware Access

As a pilot participant or product owner,
I want secure login and role-aware routing,
So that learner and owner capabilities are separated from the start.

**Acceptance Criteria:**

**Given** a pilot user has an authorized Supabase account
**When** the user signs in
**Then** the app creates or loads their profile and routes them to the correct learner or owner surface
**And** unauthenticated users cannot access learner or owner pages
**And** learner users cannot access product-owner review pages
**And** product-owner access is enforced through Supabase/RLS-compatible role checks
**And** failed or expired auth states show a clear recovery message

### Story 1.3: Capture Learner Profile and Language Preference

As a learner,
I want to set my professional background and preferred interaction language,
So that the learning workspace and tutor can support my context.

**Acceptance Criteria:**

**Given** a learner signs in for the first time
**When** they open the onboarding flow
**Then** they can choose petroleum/operations engineer, Python-capable data analyst, or other relevant profile
**And** they can choose Vietnamese, English, or bilingual preference for UI/tutor interaction
**And** the profile and language preference persist after refresh, logout, and login
**And** bilingual UI labels preserve English technical terms where appropriate
**And** missing required onboarding fields show accessible validation messages

### Story 1.4: Present MVP Outcome, Scope, and Safety Boundaries

As a learner,
I want to understand what the MVP will and will not help me do,
So that I treat anomaly detection results as learning/prototype evidence rather than operational truth.

**Acceptance Criteria:**

**Given** a learner is completing onboarding or viewing the workspace for the first time
**When** the outcome and scope screen is shown
**Then** it clearly states that the target outcome is a Petrobras 3W anomaly detection prototype
**And** it states that outputs are for learning and prototype development only
**And** it excludes live SCADA, historian, production data, real-time monitoring, production alarms, automated deployment, arbitrary document upload, and user well-data upload from the MVP flow
**And** it requires acknowledgement before entering the main learner workspace
**And** the safety message remains accessible later from the app shell or help area

### Story 1.5: Build the Guided Workspace App Shell

As a learner,
I want a clear guided workspace with navigation, current context, and support areas,
So that I always know where I am and what major area I can access.

**Acceptance Criteria:**

**Given** an authenticated learner has completed onboarding
**When** they open the learner workspace
**Then** they see a desktop-first app shell with left navigation, central workspace, and right contextual panel region
**And** navigation includes learning path, notebook exercises, capstone prototype, tutor sources, and account/profile access
**And** the shell supports status labels for Not started, In progress, Complete, Blocked, Needs interpretation, Ready to submit, and Submitted
**And** the right contextual panel can host tutor/capstone/source context in later stories without layout changes
**And** tablet and mobile layouts collapse navigation/context regions while preserving reading, tutor chat, and progress review usability
**And** the layout uses semantic landmarks, visible focus states, and text/icon status cues rather than color alone

## Epic 2: Guided Curriculum, Progress, and Bilingual Learning Path

Learners can follow a structured time-series and anomaly detection curriculum, see modules/lessons/exercises/capstone tasks in sequence, understand prerequisites and capstone relevance, track progress, resume where they left off, and use bilingual terminology support throughout the learning path.

### Story 2.1: Seed the Guided Curriculum Structure

As a learner,
I want to see a structured curriculum from time-series fundamentals to anomaly detection prototype completion,
So that I understand the path from learning concepts to building the capstone.

**Acceptance Criteria:**

**Given** the learner opens the learning path
**When** curriculum data is loaded
**Then** modules, lessons, exercises, and capstone-linked tasks appear in a structured sequence
**And** each module shows whether it is required or optional enrichment
**And** each module includes prerequisite expectations
**And** each module explains why it matters for the Petrobras 3W capstone prototype
**And** curriculum content is stored as maintainable seed data rather than hard-coded page-only text

### Story 2.2: Implement Module Map and Next Recommended Step

As a learner,
I want to see where I am in the curriculum and what to do next,
So that I can continue learning without deciding the path myself.

**Acceptance Criteria:**

**Given** a learner has curriculum access
**When** they open the dashboard or learning path
**Then** the Module Map shows module list, lesson/exercise count, completion state, current marker, prerequisite notes, and capstone connection
**And** a Learning Step Card shows the next recommended action with title, type, rationale, required/optional indicator, progress state, and primary action
**And** the next step updates when the learner completes lessons or exercises
**And** blocked or locked steps explain the prerequisite instead of only disabling the action

### Story 2.3: Persist Learning Progress and Resume Position

As a learner,
I want my lesson, exercise, and capstone-related progress to persist,
So that I can resume after interruption without losing state.

**Acceptance Criteria:**

**Given** a learner completes or starts a learning item
**When** progress is saved
**Then** the system stores status as Not started, In progress, Complete, Blocked, or relevant capstone status
**And** progress persists after refresh, logout, and login
**And** the dashboard can resume the learner from their last known learning position
**And** progress updates complete without requiring page reloads
**And** failed saves show a recovery message and preserve the learner's current UI state

### Story 2.4: Deliver Lesson Content with Domain Interpretation Prompts

As a learner,
I want lessons to connect ML concepts to production well and sensor-data contexts,
So that I can explain model outputs in operational language.

**Acceptance Criteria:**

**Given** a learner opens a lesson
**When** lesson content is displayed
**Then** it includes the core concept, petroleum/well context, relevant sensor-data framing, and capstone relevance
**And** it includes prompts that ask the learner to interpret model outputs in operational language
**And** prompts can require uncertainty and expert-validation notes where relevant
**And** lesson content distinguishes dataset labels, model predictions, anomaly scores, thresholds, and operational interpretation
**And** chart or visual-output references include textual interpretation prompts

### Story 2.5: Provide Curated Resources and Bilingual Terminology Support

As a learner,
I want curated resources and bilingual terminology support inside each module,
So that I can understand technical content in Vietnamese and English without separate learning paths.

**Acceptance Criteria:**

**Given** a learner views a module or lesson
**When** resources and terminology are shown
**Then** the learner can access curated learning resources associated with the module
**And** key AI/ML and petroleum terms show English technical terms with Vietnamese explanation where available
**And** bilingual content remains readable in headings, buttons, status labels, and lesson text without overflow
**And** learners can use the same curriculum path regardless of language preference
**And** terminology content is structured for maintainable updates

## Epic 3: Controlled Corpus and Context-Aware AI Tutor

Learners can ask a bilingual AI tutor for help during lessons, exercises, and capstone work; the tutor uses current learning context, retrieves from a controlled indexed document corpus, provides source-aware answers, handles unsupported questions safely, and captures learner feedback for review.

### Story 3.1: Index the Controlled Reference Corpus

As a product owner,
I want the controlled reference corpus indexed for retrieval,
So that tutor answers can be grounded in approved learning and domain materials.

**Acceptance Criteria:**

**Given** approved reference files exist in the configured corpus folder
**When** the ingestion script runs
**Then** it chunks supported files, stores document metadata, stores chunk text, and stores embedding vectors in Supabase
**And** ingestion uses an explicit whitelist for source folder and file types
**And** ingestion does not index planning artifacts or arbitrary learner uploads
**And** document metadata distinguishes reference corpus content from curriculum content
**And** ingestion failures report which files failed without deleting previously indexed valid chunks

### Story 3.2: Show Tutor Corpus Visibility to Learners

As a learner,
I want to see what controlled corpus the tutor can use,
So that I understand when answers are grounded in approved references.

**Acceptance Criteria:**

**Given** a learner opens tutor sources or a module context
**When** controlled corpus metadata is available
**Then** the learner can see the available reference documents or source groups used for tutor grounding
**And** the UI explains that corpus-grounded answers use these approved materials
**And** the UI distinguishes reference documents from curriculum lessons
**And** unavailable or empty corpus states explain that source-grounded answers may be limited
**And** controlled documents are not exposed beyond intended learner/tutor use

### Story 3.3: Build Context-Aware Tutor Message Endpoint

As a learner,
I want tutor answers to use my current lesson, exercise, or capstone context,
So that help is relevant to the work I am doing.

**Acceptance Criteria:**

**Given** a learner submits a tutor question from a lesson, exercise, or capstone context
**When** `/api/tutor/messages` receives the request
**Then** it validates the request payload with Zod
**And** it includes learner context such as module, lesson, exercise, capstone step, and language preference when building the tutor request
**And** it retrieves relevant controlled corpus chunks when document grounding is needed
**And** it stores tutor conversation, user message, assistant response, context metadata, and citation metadata
**And** AI provider calls and Supabase service-role operations occur only on the server

### Story 3.4: Implement Context Tutor Panel Chat Experience

As a learner,
I want to ask the tutor questions from the current workspace context,
So that I can recover from confusion without leaving the learning flow.

**Acceptance Criteria:**

**Given** a learner is in the guided workspace
**When** they open the Context Tutor Panel
**Then** the panel shows the current context label, chat history, input area, source/context cue area, and response feedback controls
**And** learners can ask questions in Vietnamese, English, or a mix of both
**And** the panel shows an immediate loading or streaming state after submission
**And** user input is preserved if the tutor request fails
**And** the chat supports keyboard operation and clear accessible labels

### Story 3.5: Provide Source-Aware and Unsupported Tutor Answers

As a learner,
I want tutor answers to show grounding and uncertainty,
So that I can trust useful answers without mistaking unsupported claims for facts.

**Acceptance Criteria:**

**Given** the tutor generates an answer using retrieved corpus chunks
**When** the response is shown
**Then** it displays source/context cues tied to structured citation metadata
**And** it preserves English technical terms while supporting Vietnamese explanation
**And** it reinforces that prototype outputs require expert validation where relevant
**And** if available materials do not support the answer, the tutor states that the corpus does not contain enough evidence
**And** unsupported-answer states suggest a next learning action or source review instead of fabricating

### Story 3.6: Capture Tutor Feedback and Flagged Responses

As a learner,
I want to rate or flag tutor responses,
So that unclear or unsupported answers can improve the pilot learning experience.

**Acceptance Criteria:**

**Given** a tutor response is displayed
**When** the learner marks it useful, unclear, or suspected unsupported
**Then** the feedback is stored with the tutor message, learner, current context, and timestamp
**And** the learner can optionally add a short note
**And** feedback submission shows success, loading, and error states
**And** duplicate rapid submissions are prevented or handled safely
**And** product-owner review data can later aggregate tutor feedback signals by module, exercise, or capstone context

## Epic 4: Notebook-Guided Exercises and Recovery Workflow

Learners can open notebook-guided exercises from the curriculum, follow setup instructions and expected checkpoints, mark completion, connect each exercise to prototype capability, and recover from notebook setup, dataset loading, model execution, or metric interpretation blockers.

### Story 4.1: Define Notebook Exercise Metadata and Links

As a learner,
I want each notebook-guided exercise to have clear metadata and access guidance,
So that I know what the exercise is for before leaving the web app.

**Acceptance Criteria:**

**Given** notebook exercise metadata exists in the curriculum
**When** a learner views an exercise
**Then** the exercise shows objective, module connection, prototype capability supported, prerequisite expectations, and notebook access link or local setup instruction
**And** the metadata distinguishes notebook-guided work from in-app lesson content
**And** the UI clearly states that notebook execution happens outside the core web app in MVP
**And** unavailable notebook links show fallback setup guidance instead of a broken dead end

### Story 4.2: Implement Notebook Handoff Panel

As a learner,
I want a structured notebook handoff before opening an exercise,
So that external notebook work still feels connected to my learning path.

**Acceptance Criteria:**

**Given** a learner opens a notebook exercise from a lesson or exercise page
**When** the Notebook Handoff Panel is displayed
**Then** it includes exercise objective, setup instructions, notebook open action, expected checkpoints, troubleshooting link, mark-checkpoint-complete action, and return-to-app guidance
**And** it shows states for Not opened, Opened, Checkpoint pending, Checkpoint complete, and Setup blocked
**And** the primary action clearly describes the outcome, such as Open notebook guidance or Mark checkpoint complete
**And** the panel is keyboard accessible and does not rely on color alone for state

### Story 4.3: Track Notebook Checkpoints and Exercise Completion

As a learner,
I want to mark notebook checkpoints and exercises complete,
So that my exercise progress contributes to the guided learning path.

**Acceptance Criteria:**

**Given** a learner completes a notebook checkpoint outside the app
**When** they return and mark the checkpoint complete
**Then** the system stores checkpoint status and exercise completion status for that learner
**And** exercise progress updates the Learning Step Card, Module Map, and relevant progress indicators
**And** completion can update capstone-related readiness where applicable
**And** progress persists after refresh, logout, and login
**And** failed saves preserve current state and show a retry path

### Story 4.4: Provide Notebook Setup and Dataset Loading Recovery

As a learner,
I want recovery guidance when notebook setup or dataset loading fails,
So that I can continue without abandoning the exercise.

**Acceptance Criteria:**

**Given** a learner is blocked during notebook setup or dataset loading
**When** they open troubleshooting guidance
**Then** they can see recovery steps for environment setup, missing package, broken notebook link, dataset path, and Petrobras 3W loading issues
**And** they can mark the exercise as blocked if they cannot continue
**And** blocked state appears in progress views with a clear recovery action
**And** the Context Tutor Panel can receive the current exercise/blocker context when the learner asks for help
**And** recovery content avoids implying that the web app runs notebook code directly

### Story 4.5: Provide Model Execution and Metric Interpretation Recovery

As a learner,
I want guidance when model output or metrics are confusing,
So that I can interpret notebook results instead of just running code.

**Acceptance Criteria:**

**Given** a learner is working on model execution, anomaly scores, thresholds, or metrics
**When** they open exercise troubleshooting or interpretation guidance
**Then** the app provides guidance for common blockers such as too many flagged anomalies, no flagged anomalies, confusing precision/recall tradeoff, threshold changes, false positives, missed detections, and noisy signals
**And** guidance connects the issue back to the current concept and prototype capability
**And** guidance prompts the learner to document uncertainty and expert-validation needs where relevant
**And** the learner can ask the tutor from this context without re-entering exercise details

## Epic 5: Petrobras 3W Capstone Prototype Workflow

Learners can complete the Petrobras 3W capstone workflow, follow a checklist for data preparation through interpretation, compare at least two anomaly detection methods, document threshold/metric tradeoffs and limitations, track capstone status separately, and submit a final artifact summary.

### Story 5.1: Present Petrobras 3W Capstone Dataset Path

As a learner,
I want clear guidance for Petrobras 3W as the default capstone dataset,
So that I can start the prototype workflow with the expected data source.

**Acceptance Criteria:**

**Given** a learner opens the capstone area
**When** dataset guidance is displayed
**Then** it identifies Petrobras 3W as the default capstone dataset path
**And** it provides setup guidance, expected dataset role, and learning tasks linked to the prototype
**And** it explains that user well-data upload is outside the MVP required flow
**And** it frames dataset usage for learning/prototype work rather than operational monitoring
**And** dataset guidance can be referenced from related notebook exercises

### Story 5.2: Implement Capstone Progress Rail and Checklist

As a learner,
I want a capstone checklist that stays visible across the workflow,
So that I know what prototype evidence remains to complete.

**Acceptance Criteria:**

**Given** a learner enters the capstone workflow
**When** the Capstone Progress Rail is displayed
**Then** it shows milestones for data preparation, model training, anomaly scoring, visualization, evaluation, interpretation, limitations, and artifact summary
**And** each milestone can show Not started, In progress, Complete, Needs interpretation, or Ready to submit where applicable
**And** capstone completion status is shown separately from lesson completion status
**And** capstone progress remains accessible from dashboard, lesson, notebook, and capstone pages
**And** warning/uncertainty states do not use production alarm visual patterns

### Story 5.3: Record Model Comparison Evidence

As a learner,
I want to record which anomaly detection methods I compared,
So that my capstone shows evidence of prototype experimentation.

**Acceptance Criteria:**

**Given** a learner has completed relevant notebook or capstone work
**When** they update model comparison evidence
**Then** they can record at least two anomaly detection methods used
**And** supported methods include statistical thresholds, Isolation Forest, Local Outlier Factor, One-Class SVM, Autoencoder, or LSTM Autoencoder where available in curriculum guidance
**And** they can record brief notes on anomaly scores, visualization output, and method behavior
**And** the capstone checklist reflects whether model comparison evidence is complete
**And** the UI avoids implying that model outputs are production alarms

### Story 5.4: Capture Threshold, Metric, and Tradeoff Rationale

As a learner,
I want to document threshold choices, evaluation metrics, and tradeoffs,
So that I can explain why the prototype flags anomalies the way it does.

**Acceptance Criteria:**

**Given** a learner is completing evaluation-related capstone work
**When** they enter threshold and metric rationale
**Then** they can document threshold choice, precision, recall, F1-score, false positives, missed detections, and early-warning tradeoffs
**And** prompts explain these metrics in operational language
**And** missing required rationale prevents the capstone from being ready to submit
**And** saved rationale persists after refresh, logout, and login
**And** validation messages identify missing fields clearly

### Story 5.5: Capture Limitations and Expert Validation Notes

As a learner,
I want to document limitations and expert validation needs,
So that my capstone does not overclaim operational certainty.

**Acceptance Criteria:**

**Given** a learner is completing interpretation or limitations work
**When** they add limitation notes
**Then** they can document noisy sensors, missing labels, class imbalance, false positives, missed detections, concept drift, and other observed limitations
**And** they must include an expert-validation note before final submission
**And** the UI reinforces that prototype outputs do not prove operational truth
**And** limitations are visible in the capstone artifact summary
**And** incomplete limitation notes show a Needs interpretation or missing-section state

### Story 5.6: Build and Submit Final Capstone Artifact Summary

As a learner,
I want to assemble and submit a final capstone artifact summary,
So that I can demonstrate the prototype I built and what it does and does not prove.

**Acceptance Criteria:**

**Given** a learner has recorded capstone evidence
**When** they open the Artifact Summary Builder
**Then** it includes sections for methods used, dataset/window notes, results summary, visualization notes, threshold/metric rationale, limitations, and expert validation note
**And** the learner can save a draft before all required sections are complete
**And** the summary cannot be submitted until required sections are complete
**And** submitted summaries persist and become reviewable by product owners in Epic 6
**And** the submitted view clearly states that the artifact is a learning/prototype summary, not a production deployment record

## Epic 6: Pilot Owner Review and MVP Validation Signals

Product owners can review pilot learner progress, capstone completion, tutor feedback, learner blockers, learner feedback, and submitted artifact summaries so they can evaluate MVP success and distinguish validation metrics from post-MVP investment ideas.

### Story 6.1: Build Product Owner Pilot Review Dashboard

As a product owner,
I want a compact dashboard of pilot learner progress,
So that I can see whether the cohort is moving toward prototype completion.

**Acceptance Criteria:**

**Given** an authenticated product owner opens the owner view
**When** pilot learner data is available
**Then** the dashboard shows cohort-level module progress, exercise progress, capstone progress, and completion counts
**And** learner-facing pages remain inaccessible from the owner role unless explicitly authorized
**And** learners cannot access the owner dashboard
**And** dashboard loading, empty, and error states are visible and actionable
**And** the layout uses compact professional density suitable for repeated review

### Story 6.2: Implement Pilot Review Table and Blocker Signals

As a product owner,
I want to identify learner blockers and drop-off points,
So that I know where the MVP learning path needs improvement.

**Acceptance Criteria:**

**Given** learners have progress, blocked states, or incomplete activities
**When** the owner reviews the Pilot Review Table
**Then** each learner row shows learner profile, module progress, exercise progress, capstone progress, blocker indicator, tutor feedback count, and artifact summary status
**And** the owner can identify common stall points across modules, exercises, and capstone milestones
**And** blocked states distinguish notebook setup, dataset loading, model execution, metric interpretation, tutor issue, and capstone interpretation where data exists
**And** status indicators use text/icons and not color alone
**And** no raw sensitive tutor message content is exposed unless explicitly needed for review

### Story 6.3: Review Tutor Feedback and Grounding Signals

As a product owner,
I want to review tutor feedback and flagged answer signals,
So that I can identify grounding, clarity, and curriculum gaps.

**Acceptance Criteria:**

**Given** learners have rated or flagged tutor responses
**When** the owner opens tutor feedback review
**Then** the owner can see counts and trends for useful, unclear, and suspected unsupported responses
**And** feedback can be grouped by module, exercise, capstone step, or source context
**And** suspected unsupported responses are visually distinct from ordinary negative feedback
**And** the view supports identifying whether issues are likely corpus gaps, tutor clarity gaps, or curriculum gaps
**And** the view does not expose controlled reference documents beyond intended review scope

### Story 6.4: Review Submitted Capstone Artifact Summaries

As a product owner,
I want to review submitted capstone artifact summaries,
So that I can evaluate whether learners produced credible prototype evidence.

**Acceptance Criteria:**

**Given** learners have submitted capstone artifact summaries
**When** the owner opens capstone review
**Then** the owner can see submitted summaries with methods used, results summary, threshold/metric rationale, limitations, and expert-validation notes
**And** the owner can distinguish draft, missing-section, ready-to-submit, submitted, and needs-review states
**And** summaries clearly remain learning/prototype evidence and not production deployment records
**And** the owner can identify whether completion signals support pilot validation targets
**And** artifact review remains restricted to product-owner role

### Story 6.5: Capture Learner Feedback and MVP Validation Notes

As a product owner,
I want learners to provide feedback and see it summarized for MVP validation,
So that I can decide what to improve or invest in after the pilot.

**Acceptance Criteria:**

**Given** learners are using lessons, tutor support, notebook exercises, or capstone workflow
**When** they submit feedback
**Then** they can rate or comment on confusion, tutor usefulness, curriculum usefulness, and capstone difficulty
**And** feedback is stored with learner, context, rating/category, optional note, and timestamp
**And** the owner dashboard summarizes feedback for MVP validation
**And** the owner view distinguishes MVP validation metrics from post-MVP growth ideas
**And** feedback submission and review include loading, success, empty, and error states
