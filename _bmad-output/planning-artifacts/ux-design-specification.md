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
  - 9
  - 10
  - 11
  - 12
  - 13
  - 14
lastStep: 14
status: complete
inputDocuments:
  - "_bmad-output/planning-artifacts/prd.md"
  - "_bmad-output/planning-artifacts/product-brief-Learning AI Agent.md"
  - "_bmad-output/planning-artifacts/product-brief-Learning AI Agent-distillate.md"
externalReferences:
  - "Coursera UX patterns"
---

# UX Design Specification Learning AI Agent

**Author:** Huu Tung
**Date:** 2026-05-11

---

<!-- UX design content will be appended sequentially through collaborative workflow steps -->

## Executive Summary

### Project Vision

Learning AI Agent is a desktop-first guided learning web app that helps working professionals build a prototype anomaly detector for production well time-series data. The UX should feel like a focused learning workspace, not a generic course marketplace or industrial monitoring dashboard.

The experience should combine Coursera-like learning structure with AI tutor support and capstone-oriented workflow. Learners should always know where they are, what to do next, why the current module matters, and how each activity contributes to the final Petrobras 3W anomaly detection prototype.

### Target Users

Primary users are petroleum engineers and operations engineers who understand well behavior but are new to ML. They need confidence, guided sequencing, bilingual explanations, and operational interpretation prompts.

Secondary primary users are Python-capable data analysts who understand code and ML basics but need petroleum-domain context. They need signal interpretation, domain vocabulary, dataset framing, and guidance translating model outputs into operational language.

A product owner or pilot lead also needs a review experience for cohort progress, learner blockers, tutor usefulness, and capstone completion signals.

### Key Design Challenges

- The product must balance learning flow, AI tutor chat, document grounding, notebook exercises, and capstone progress without overwhelming users.
- The UX must support bilingual Vietnamese-English learning while preserving English technical terms.
- Learners must understand that model outputs are prototype evidence, not production alarms or operational instructions.
- Notebook-guided work happens outside the core web app, so the UX must create a clear handoff and recovery path.
- The app must serve users with different starting points: domain experts new to ML and data analysts new to petroleum context.

### Design Opportunities

- Use a Coursera-inspired module and next-step structure, but specialize it around one capstone outcome.
- Make the capstone checklist the central progress anchor so learners see prototype completion as the goal.
- Use tutor context awareness as a UX advantage: tutor help should know the active module, exercise, dataset, and capstone step.
- Provide bilingual terminology support that helps users learn in Vietnamese while retaining technical English vocabulary.
- Build trust through source-aware tutor answers, corpus visibility, uncertainty framing, and explicit safety guardrails.

## Core User Experience

### Defining Experience

The core experience is a guided learning workspace that keeps the learner oriented around one outcome: completing a production-well anomaly detection prototype. The learner repeatedly moves through a loop of seeing the next recommended step, learning the concept, asking the AI tutor for clarification, completing a notebook-guided activity, and updating capstone progress.

The product should feel like a focused professional learning cockpit. It should not feel like a broad course marketplace, a chat-only assistant, or an industrial monitoring dashboard.

### Platform Strategy

The MVP is a desktop-first web application. Desktop and laptop usage are primary because notebook-guided exercises, dataset setup, model comparison, and capstone interpretation require focused work.

Mobile should support reading, tutor chat, and progress review, but full capstone work can direct learners back to desktop. The interface should assume mouse and keyboard as the primary interaction model, with baseline keyboard accessibility.

Offline functionality is not required for MVP.

### Effortless Interactions

The following interactions should require minimal thought:

- Finding the next recommended learning step.
- Understanding current module, exercise, and capstone progress.
- Asking the tutor a question in Vietnamese or English from the current context.
- Seeing why a module or exercise matters for the final prototype.
- Opening notebook guidance and returning to mark progress.
- Recording capstone interpretation, limitations, and completion status.
- Seeing source/context cues for document-grounded tutor answers.

### Critical Success Moments

The first critical success moment is onboarding clarity: the learner understands that the product will guide them toward a Petrobras 3W anomaly detection prototype, not a generic AI course.

The second critical success moment is contextual tutor help: the learner asks a question while stuck and receives an answer tied to the active module, exercise, or reference corpus.

The third critical success moment is capstone progress: the learner sees their prototype taking shape through completed data preparation, model comparison, visualization, interpretation, and limitations.

The final success moment is prototype confidence: the learner can explain what their anomaly detection prototype shows, what it does not prove, and why expert validation remains necessary.

### Experience Principles

- Always show the next useful step.
- Keep the capstone visible as the learning destination.
- Make tutor help contextual, source-aware, and bilingual.
- Preserve English technical terminology while explaining concepts clearly in Vietnamese when needed.
- Treat notebook work as part of the learning flow, not an external interruption.
- Frame anomaly detection output as learning evidence, not operational truth.
- Prefer focused professional clarity over decorative course-platform design.

## Desired Emotional Response

### Primary Emotional Goals

The primary emotional goal is calm competence. Learners should feel that the system is helping them make steady progress through a difficult applied AI topic without overwhelming them.

The product should make users feel:

- Guided: there is always a clear next step.
- Capable: complex AI/ML topics feel learnable and connected to their work.
- In control: progress, blockers, and capstone state are visible.
- Supported: tutor help is available in context when they get stuck.
- Trusting but critical: the system is useful, but it does not overclaim model certainty or operational authority.

### Emotional Journey Mapping

When first starting, learners should feel oriented rather than intimidated. The opening experience should make the outcome clear: build a Petrobras 3W anomaly detection prototype through a guided path.

During learning, users should feel focused and supported. The module structure should reduce decision fatigue, while the tutor should help them recover from confusion without leaving the product.

During notebook work, users should feel that the external notebook is still part of the product experience. Setup guidance, checkpoints, and return-to-progress actions should reduce abandonment.

During capstone progress, learners should feel accomplishment as each piece of the prototype becomes visible: data preparation, model comparison, visualization, evaluation, interpretation, and limitations.

After completion, users should feel professionally more capable. They should be able to explain their prototype with appropriate confidence and caution.

When something goes wrong, users should feel recoverable frustration rather than failure. The UX should offer troubleshooting, context-aware tutor support, and clear next recovery steps.

### Micro-Emotions

Critical micro-emotions:

- Confidence over confusion.
- Trust over skepticism.
- Focus over overwhelm.
- Accomplishment over passive completion.
- Recovery over abandonment.
- Professional seriousness over entertainment.

Negative emotions to avoid:

- Feeling lost in a course catalog.
- Feeling judged by quiz-like interactions.
- Feeling tricked by overconfident AI answers.
- Feeling that notebook work is disconnected from the learning path.
- Feeling that the app is pretending to be a production monitoring system.

### Design Implications

- To create guidance, every main screen should show current position, next step, and relationship to the capstone.
- To create confidence, lessons should use clear progression, plain explanations, and bilingual terminology support.
- To create trust, tutor answers should show source/context cues and acknowledge unsupported answers.
- To create focus, dashboards should prioritize learning state, tutor access, and capstone progress over decorative content.
- To create accomplishment, capstone milestones should be visible and meaningful.
- To create recovery, notebook exercises should include setup guidance, checkpoints, and troubleshooting routes.
- To prevent overconfidence, model output screens and capstone prompts should reinforce uncertainty and expert validation.

### Emotional Design Principles

- Make progress visible before adding complexity.
- Keep tone professional, calm, and direct.
- Support the learner without making the experience feel remedial.
- Treat confusion as a normal learning state with a clear recovery path.
- Build trust through transparency, not visual polish alone.
- Celebrate prototype progress through evidence of work completed, not decorative rewards.

## UX Pattern Analysis & Inspiration

### Inspiring Products Analysis

#### Coursera

Coursera is the primary UX reference for Learning AI Agent because it handles structured self-paced learning, module progression, assignment framing, and progress visibility well. Its strongest transferable pattern is that learners can understand the course structure, expected effort, current progress, and next activity without needing to design their own path.

Coursera patterns relevant to Learning AI Agent:

- Course/module structure gives learners a clear learning map.
- Progress tracking helps learners understand what has been completed and what remains.
- Assignments and projects provide applied proof of learning.
- Course pages set expectations around target skills, level, duration, and outcomes.
- Learners can move through content at their own pace while still seeing a recommended sequence.

Learning AI Agent should adapt these patterns around a narrower and more applied outcome: completing a Petrobras 3W anomaly detection prototype.

### Transferable UX Patterns

- **Guided module map:** Use a structured sequence of modules, lessons, exercises, and capstone steps.
- **Persistent next step:** Always show the next recommended action, especially on the dashboard and module pages.
- **Progress visibility:** Show lesson, exercise, and capstone completion separately so prototype progress does not get buried inside course progress.
- **Outcome framing:** Clearly connect every module to the final anomaly detection prototype.
- **Applied project spine:** Treat the capstone as the organizing center of the learning experience, not just a final assignment.
- **Skill/terminology framing:** Show the technical terms and skills each module builds, especially English ML terms with Vietnamese explanations.
- **Self-paced structure:** Let learners resume where they left off and recover from blockers without losing context.

### Anti-Patterns to Avoid

- **Course marketplace overload:** Do not present broad catalogs, promotional cards, or too many learning options in MVP.
- **Passive video-course pattern:** Do not make completion feel like watching content; the product must drive prototype progress.
- **Disconnected assignment handoff:** Notebook work must feel connected to module progress and capstone state.
- **Generic chatbot placement:** Tutor chat should not feel like a separate support widget; it should know the current learning context.
- **Over-gamified progress:** Avoid decorative badges or reward mechanics that weaken the professional tone.
- **Production-dashboard confusion:** Do not use industrial alarm/dashboard patterns that imply operational monitoring.

### Design Inspiration Strategy

**Adopt:**

- Coursera-style module sequencing, progress tracking, and next-step clarity.
- Clear course outcome framing, adapted to a single prototype objective.
- Applied project structure where exercises build toward a final artifact.

**Adapt:**

- Replace generic course progress with three progress layers: learning path, notebook exercises, and capstone prototype.
- Replace broad assignment framing with notebook-guided implementation checkpoints.
- Replace generic discussion/help patterns with context-aware AI tutor support.
- Add bilingual terminology and source-aware tutor cues as product-specific trust patterns.

**Avoid:**

- Broad marketplace navigation.
- Marketing-heavy landing-page patterns inside the app.
- Visual clutter from course cards, badges, promotional recommendations, or unrelated content.
- Any interface pattern that makes anomaly detection output look like a live operational alarm.

## Design System Foundation

### 1.1 Design System Choice

Learning AI Agent should use a themeable web design system based on Tailwind CSS and shadcn/ui-style components.

This approach provides a practical balance between development speed, accessibility-minded defaults, visual consistency, and enough customization for a specialized professional learning product.

### Rationale for Selection

A fully custom design system would slow MVP delivery without adding enough product value. A rigid established system may make the app feel too generic or enterprise-heavy. A themeable component system gives the team proven building blocks while allowing the product to develop a calm, focused, professional identity.

This design system direction supports the product's main UX needs:

- Structured module navigation.
- Learner dashboard and progress views.
- AI tutor chat interface.
- Capstone checklist and artifact summary.
- Notebook guidance and recovery flows.
- Pilot/cohort review screens.
- Bilingual Vietnamese-English content presentation.

### Implementation Approach

The UX should rely on reusable components for:

- App shell and sidebar navigation.
- Module list and lesson pages.
- Progress indicators.
- Tabs for learning, exercise, tutor, and capstone views.
- Tutor chat panel.
- Checklist controls.
- Dialogs and confirmation states.
- Feedback controls.
- Tables or compact lists for pilot review.
- Alert and notice components for safety/scope messaging.

The component system should prioritize clarity, accessibility, and layout stability over decorative variety.

### Customization Strategy

The visual language should feel calm, professional, and work-focused. It should use restrained color, clear typography, consistent spacing, and strong information hierarchy.

Customization should focus on:

- Bilingual typography readability.
- Distinct but non-alarming progress and status states.
- Source-aware tutor answer styling.
- Capstone milestone visibility.
- Safety and uncertainty messaging that is noticeable but not frightening.
- Dashboard density that supports repeated use without visual fatigue.

Cards should be used for individual repeated items such as modules, exercises, and cohort rows, not for every page section. The interface should avoid nested cards, decorative gradients, oversized hero layouts, and gamified reward visuals.

## 2. Core User Experience

### 2.1 Defining Experience

The defining experience is: follow the next step to build your prototype.

Learning AI Agent should make the learner feel that a complex AI/ML goal has been broken into a clear sequence of achievable work. The product's core interaction is not "watch a lesson" or "ask a chatbot." It is a guided step that combines learning content, contextual tutor help, notebook practice, and capstone progress.

Each step should answer four questions:

- What am I doing now?
- Why does this matter for the final prototype?
- What help can I get if I am stuck?
- What progress did I just make?

If this interaction works, the rest of the product has a strong foundation.

### 2.2 User Mental Model

Petroleum engineers think in terms of operational behavior, equipment/sensor signals, abnormal conditions, and decision support. They may not naturally think in terms of model pipelines, thresholds, or evaluation metrics.

Data analysts think in terms of data preparation, code, models, charts, and metrics. They may not naturally understand well behavior, operational risk, or why expert validation matters.

The UX must bridge both mental models. It should connect domain concepts to ML workflow and connect ML outputs back to operational interpretation.

Users currently solve this problem through scattered documents, generic AI/ML courses, notebooks, papers, and ad hoc AI chats. Their expectation is that learning AI should be hard and fragmented. The product should reset that expectation by making the next useful action obvious.

### 2.3 Success Criteria

The defining experience succeeds when:

- Learners always know the next recommended action.
- Learners understand how the current step contributes to the capstone.
- Learners can get tutor help without losing module or exercise context.
- Notebook work feels connected to the web app through setup guidance, checkpoints, and progress updates.
- Learners can see visible progress across learning, exercises, and capstone work.
- Learners finish with a prototype artifact they can explain with confidence and caution.

### 2.4 Novel UX Patterns

The UX combines established patterns in a specialized way.

Established patterns:

- Coursera-style module progression.
- Checklist-based task completion.
- Tutor/chat assistance.
- Notebook-guided exercises.
- Dashboard progress tracking.

Novel combination:

- The module path, AI tutor, notebook exercise, document corpus, and capstone checklist all share one context: production-well anomaly detection.
- The tutor is not a generic floating assistant; it is a context-aware learning partner tied to the learner's current module, exercise, and capstone state.
- The capstone is not only a final assignment; it is visible throughout the experience as the destination.

This does not require users to learn a new interaction model from scratch. It combines familiar learning and productivity patterns around a more focused outcome.

### 2.5 Experience Mechanics

**Initiation**

The learner starts from a dashboard that shows current learning position, next recommended action, and capstone progress. The dashboard should make the final prototype outcome visible from the beginning.

**Interaction**

The learner opens the next module or exercise. The screen provides the concept, why it matters, related terminology, tutor access, and any notebook-guided action. If the learner asks for help, the tutor uses the current context and controlled reference corpus.

**Feedback**

The learner sees progress indicators for lesson completion, exercise completion, and capstone completion. Tutor answers include source/context cues where possible. Notebook exercises include checkpoints so the learner can tell whether they are on track.

**Completion**

A step is complete when the learner records the relevant learning or prototype progress. The product then shows the next useful step and updates the capstone state. Capstone completion requires a final artifact summary with methods, results, interpretation, limitations, and expert validation notes.

## Visual Design Foundation

### Color System

Learning AI Agent should use a calm professional color system built around neutral surfaces, clear text contrast, and restrained technical accents.

Recommended color roles:

- Primary: deep blue or blue-teal for primary actions, active navigation, and learning progress.
- Secondary: neutral slate/gray for structure, dividers, metadata, and inactive states.
- Success: muted green for completed lessons, completed exercises, and validated capstone milestones.
- Warning: amber used sparingly for uncertainty, caution, and prototype limitations.
- Error: red used only for actual errors, not anomaly detection results by default.
- Info: soft blue for tutor source/context cues and learning guidance.
- Background: light neutral workspace with high readability.
- Dark mode: optional post-MVP unless implementation cost is low.

The palette must avoid visual patterns that resemble live industrial alarms. Anomaly-related learning content should use neutral analytical styling unless showing explicit warnings about interpretation.

### Typography System

Typography should prioritize reading comprehension, bilingual support, and technical clarity.

Recommended typography approach:

- Use a modern sans-serif font with strong Vietnamese diacritic support.
- Body text should be comfortable for long-form learning content.
- Technical terms, dataset names, model names, and code-related labels should use a clear monospace or code style only where needed.
- Headings should be compact and informative, not hero-scale.
- English technical terms should remain visually readable inside Vietnamese explanations.

Type hierarchy should support:

- Dashboard labels and progress summaries.
- Lesson headings and section headings.
- Tutor chat messages.
- Notebook instructions and checkpoints.
- Capstone checklist items.
- Source/reference cues.

### Spacing & Layout Foundation

The layout should be desktop-first and moderately dense. Users should be able to scan module state, current task, tutor access, and capstone progress without excessive scrolling.

Recommended layout foundation:

- Use an 8px spacing base.
- Use stable app-shell structure with sidebar navigation.
- Main content should use constrained readable width for lessons.
- Tutor/capstone panels should be available without disorienting page changes.
- Cards should be reserved for repeated items such as modules, exercises, milestones, feedback rows, and cohort rows.
- Avoid nested cards and decorative section containers.
- Use tabs or segmented navigation for learning, exercise, tutor, and capstone views where appropriate.

### Accessibility Considerations

- Text contrast should meet baseline WCAG-minded expectations.
- UI state should not rely on color alone.
- Progress, warnings, tutor source cues, and checklist state should include text or icon labels.
- Keyboard navigation should support module navigation, tutor input, checklists, dialogs, and feedback controls.
- Font sizes and line heights should support reading-heavy learning workflows.
- Visualizations should be paired with written interpretation prompts.

## Design Direction Decision

### Design Directions Explored

The UX design showcase explored six visual and interaction directions:

- Direction 1: Guided Learning Workspace.
- Direction 2: Capstone-First Dashboard.
- Direction 3: Tutor Companion Split View.
- Direction 4: Dense Pilot Operations View.
- Direction 5: Focused Lesson Mode.
- Direction 6: Dark Technical Workspace.

The showcase is available at `_bmad-output/planning-artifacts/ux-design-directions.html`.

### Chosen Direction

Use Direction 1: Guided Learning Workspace as the baseline.

Borrow selected patterns from other directions:

- Capstone emphasis from Direction 2.
- Context-aware tutor split from Direction 3.
- Pilot review density from Direction 4.
- Focused lesson mechanics from Direction 5.

Direction 6 should not be the MVP default because it risks making the product feel like a technical developer workspace rather than a professional guided learning product.

### Design Rationale

The Guided Learning Workspace best supports the core experience: follow the next step to build your prototype. It keeps module navigation, current task, tutor support, and capstone progress visible without making the interface feel like a broad course marketplace or production monitoring dashboard.

The borrowed patterns strengthen specific workflows:

- Capstone-first emphasis keeps the final prototype visible as the destination.
- Tutor split view supports context-aware help without forcing users into a separate chat-only experience.
- Dense pilot review supports product owner evaluation without overcomplicating learner screens.
- Focused lesson mechanics support deep reading, notebook handoff, and checkpoint completion.

### Implementation Approach

The MVP should implement a desktop-first app shell with:

- Left sidebar for learning path navigation.
- Main workspace for the current lesson, exercise, or capstone step.
- Right-side contextual panel for tutor support, capstone status, or source/context cues.
- Separate compact owner view for pilot progress and feedback review.
- Focus mode patterns for long-form lesson and notebook-guided work.

The design should remain calm, structured, and professional. It should use restrained visual emphasis to guide the learner toward the next action and capstone progress rather than relying on decorative visuals or gamified rewards.

## User Journey Flows

### Primary Learner Flow: From Onboarding to Prototype Progress

This flow supports both petroleum engineers and Python-capable data analysts. The learner starts with profile context, enters the guided workspace, follows the next recommended step, uses tutor support when needed, completes notebook-guided work, and updates capstone progress.

```mermaid
flowchart TD
    A[Start pilot experience] --> B[Select profile and language preference]
    B --> C[View MVP outcome: Petrobras 3W anomaly detection prototype]
    C --> D[Open guided learning dashboard]
    D --> E[Review next recommended step]
    E --> F{Step type?}
    F -->|Lesson| G[Read concept and terminology]
    F -->|Notebook exercise| H[Open notebook guidance and setup instructions]
    F -->|Capstone task| I[Open capstone checklist item]
    G --> J[Ask tutor if clarification needed]
    H --> K[Run notebook activity outside web app]
    I --> L[Record interpretation, result, or limitation]
    J --> M[Receive context-aware source-guided answer]
    K --> N[Return to app and mark checkpoint]
    L --> O[Update capstone artifact summary]
    M --> E
    N --> O
    O --> P[Show updated learning, exercise, and capstone progress]
    P --> Q{Capstone complete?}
    Q -->|No| E
    Q -->|Yes| R[Submit final prototype artifact summary]
```

### Recovery Flow: Learner Gets Stuck and Recovers

This flow covers notebook setup issues, confusing model output, unclear metrics, and unsupported tutor answers. The UX goal is recoverable frustration rather than abandonment.

```mermaid
flowchart TD
    A[Learner hits blocker] --> B{Blocker type?}
    B -->|Conceptual| C[Ask tutor from current module context]
    B -->|Notebook setup| D[Open setup guidance and expected checkpoints]
    B -->|Dataset/model output| E[Open exercise troubleshooting]
    B -->|Interpretation uncertainty| F[Open capstone interpretation prompt]
    C --> G{Tutor has source support?}
    G -->|Yes| H[Show source-aware explanation]
    G -->|No| I[Acknowledge unsupported answer and suggest next source/action]
    D --> J[Follow recovery steps]
    E --> K[Review threshold, metric, or data quality guidance]
    F --> L[Document uncertainty and expert validation note]
    H --> M[Resume current step]
    I --> M
    J --> M
    K --> M
    L --> M
    M --> N[Progress remains intact]
```

### Product Owner Pilot Review Flow

This flow supports pilot validation. The product owner needs cohort progress, blocker visibility, tutor usefulness signals, and capstone completion evidence.

```mermaid
flowchart TD
    A[Open product owner review view] --> B[View cohort progress summary]
    B --> C[Review module, exercise, and capstone completion]
    C --> D[Identify learner drop-off or blocker points]
    D --> E[Review tutor feedback and flagged answers]
    E --> F[Review submitted capstone artifact summaries]
    F --> G{Pilot success target met?}
    G -->|Yes| H[Recommend post-MVP investment path]
    G -->|No| I[Identify highest-impact UX/content fixes]
    H --> J[Prioritize growth features]
    I --> K[Prioritize MVP repair backlog]
```

### Journey Patterns

- Every learner flow starts from orientation: current state, next step, and capstone destination.
- Every lesson or exercise should expose tutor access in context.
- Every notebook handoff should include setup, checkpoint, return, and progress update.
- Every capstone action should ask for interpretation, limitation, or artifact evidence.
- Every recovery path should preserve progress and return users to the interrupted step.
- Product owner views should aggregate progress and blockers without exposing unnecessary learner-facing detail.

### Flow Optimization Principles

- Reduce decision fatigue by making the next recommended step visible.
- Keep capstone progress visible across learning and exercise flows.
- Avoid separating tutor help from the active learning context.
- Treat errors and confusion as expected states with recovery paths.
- Separate learner experience from product owner review experience.
- Use progress feedback to create accomplishment without gamified rewards.

## Component Strategy

### Design System Components

The MVP should use standard themeable design system components for common UI patterns:

- App shell and sidebar navigation.
- Buttons and icon buttons.
- Tabs and segmented controls.
- Cards for repeated items.
- Dialogs and confirmation modals.
- Forms, text inputs, textareas, and selects.
- Progress bars and status indicators.
- Tables and compact lists.
- Alerts, notices, and inline help.
- Tooltips and popovers.
- Badges for status and metadata.
- Scroll areas for lesson content and tutor chat.

These components should be styled with the visual foundation already defined: restrained color, readable typography, stable spacing, and professional density.

### Custom Components

#### Learning Step Card

**Purpose:** Shows the next recommended learning action and why it matters.

**Usage:** Dashboard, module overview, and resume flows.

**Anatomy:**
- Step title.
- Step type: lesson, notebook exercise, capstone task, review.
- Short rationale: why this step matters for the final prototype.
- Required/optional indicator.
- Progress state.
- Primary action.

**States:**
- Not started.
- In progress.
- Completed.
- Blocked.
- Optional.
- Locked by prerequisite.

**Accessibility:** State must be conveyed by text/icon, not color alone.

#### Module Map

**Purpose:** Shows the full learning path and where the learner is.

**Usage:** Sidebar, dashboard, or learning path page.

**Anatomy:**
- Module list.
- Lesson/exercise count.
- Completion state.
- Current module marker.
- Prerequisite note.
- Capstone connection note.

**States:**
- Current.
- Completed.
- Available.
- Locked.
- Optional enrichment.

#### Context Tutor Panel

**Purpose:** Provides AI tutor support scoped to the current module, exercise, or capstone step.

**Usage:** Right-side panel in learning workspace and focused lesson mode.

**Anatomy:**
- Current context label.
- Chat history.
- Input area.
- Source/context cues.
- Response feedback controls.
- Unsupported-answer notice state.

**States:**
- Ready.
- Generating.
- Answer with source cue.
- Answer without source support.
- Error.
- Flagged response.

**Accessibility:** Chat input and feedback controls must support keyboard operation and clear labels.

#### Notebook Handoff Panel

**Purpose:** Makes external notebook work feel connected to the app.

**Usage:** Notebook exercise pages and focused lesson mode.

**Anatomy:**
- Exercise objective.
- Setup instructions.
- Notebook open action.
- Expected checkpoints.
- Troubleshooting link.
- Mark checkpoint complete action.
- Return-to-app guidance.

**States:**
- Not opened.
- Opened.
- Checkpoint pending.
- Checkpoint complete.
- Setup blocked.

#### Capstone Progress Rail

**Purpose:** Keeps prototype progress visible across the experience.

**Usage:** Dashboard, right panel, capstone page, lesson pages.

**Anatomy:**
- Capstone milestone list.
- Completion state per milestone.
- Current milestone.
- Artifact summary status.
- Limitation/expert validation reminders.

**States:**
- Not started.
- In progress.
- Complete.
- Needs interpretation.
- Needs limitation note.
- Ready for artifact summary.

#### Artifact Summary Builder

**Purpose:** Helps learners record the final capstone artifact summary.

**Usage:** Capstone completion flow.

**Anatomy:**
- Methods used.
- Dataset/window notes.
- Results summary.
- Visualization notes.
- Threshold and metric rationale.
- Limitations.
- Expert validation note.
- Submit/save action.

**States:**
- Draft.
- Missing required sections.
- Ready to submit.
- Submitted.
- Needs revision.

#### Pilot Review Table

**Purpose:** Lets the product owner review cohort progress and blockers.

**Usage:** Product owner review view.

**Anatomy:**
- Learner name/profile.
- Module progress.
- Exercise progress.
- Capstone progress.
- Tutor feedback count.
- Blocker indicator.
- Artifact summary status.

**States:**
- On track.
- Blocked.
- Behind.
- Completed.
- Needs review.

### Component Implementation Strategy

Custom components should be built from standard design system primitives rather than one-off layouts. Each custom component should use shared tokens for spacing, typography, status colors, focus states, and density.

Priority should be given to components that support the defining experience:

1. Learning Step Card.
2. Module Map.
3. Context Tutor Panel.
4. Notebook Handoff Panel.
5. Capstone Progress Rail.
6. Artifact Summary Builder.
7. Pilot Review Table.

### Implementation Roadmap

**Core Components:**

- Learning Step Card.
- Module Map.
- Context Tutor Panel.
- Capstone Progress Rail.

**Supporting Components:**

- Notebook Handoff Panel.
- Artifact Summary Builder.
- Source/context cue component.
- Status badge set.

**Owner Review Components:**

- Pilot Review Table.
- Learner blocker summary.
- Tutor feedback summary.

**Enhancement Components:**

- Focus mode layout.
- Bilingual terminology glossary popover.
- Capstone milestone timeline.

## UX Consistency Patterns

### Button Hierarchy

Primary actions should represent the next useful step in the current context. Examples include Continue lesson, Open notebook guidance, Mark checkpoint complete, Save artifact summary, and Submit capstone summary.

Secondary actions should support exploration or recovery without competing with the primary action. Examples include Ask tutor, View source, Review prerequisite, Open troubleshooting, and Save draft.

Destructive or irreversible actions should be rare in MVP. When needed, they must use confirmation dialogs and clear wording.

Pattern rules:

- One dominant primary action per main workspace region.
- Use icon-only buttons only for familiar utilities and always provide accessible labels/tooltips.
- Button text should describe the action outcome, not generic labels such as "OK."
- Disabled actions should explain the missing prerequisite or required field.

### Feedback Patterns

Feedback should help users understand progress, uncertainty, and recovery options.

Success feedback:
- Use for completed lessons, completed checkpoints, saved artifact sections, and submitted capstone summaries.
- Include text confirmation, not only green color.

Warning feedback:
- Use for uncertainty, missing interpretation, unsupported tutor answer, or prototype limitation.
- Avoid making anomaly-learning warnings look like production alarms.

Error feedback:
- Use for failed save, failed tutor response, broken notebook link, or missing required artifact fields.
- Provide next recovery action.

Info feedback:
- Use for source/context cues, glossary support, prerequisite explanation, and "why this matters" notes.

### Form Patterns

Forms should be focused and progressive. The app should not present long generic forms where a guided step or checklist would work better.

Key form contexts:
- Profile and language preference.
- Exercise completion note.
- Capstone artifact summary.
- Tutor response feedback.
- Learner pilot feedback.

Pattern rules:
- Required fields must be clearly marked.
- Validation should happen near the field and explain how to fix the issue.
- Long capstone artifact forms should be broken into sections: methods, results, interpretation, limitations, expert validation.
- Save draft should be available for long artifact summaries.
- Completion state should show missing sections before submission.

### Navigation Patterns

Navigation should preserve orientation and make the next step obvious.

Primary navigation:
- Left sidebar for learning path, notebook exercises, capstone, tutor sources, and pilot review if authorized.
- Current module and current step should remain visible.
- Learners should be able to return to dashboard from any screen.

Context navigation:
- Tabs or segmented controls may switch between Learn, Exercise, Tutor, and Capstone within a module.
- Right-side panel may switch between tutor, capstone progress, and source/context cues.

Pattern rules:
- Do not hide capstone progress deep inside the course structure.
- Do not make tutor access feel detached from the current step.
- Mobile navigation may collapse, but reading/chat/progress review must remain usable.

### Progress and Status Patterns

The product should show three distinct progress layers:

- Learning progress: modules and lessons.
- Exercise progress: notebook checkpoints.
- Capstone progress: prototype milestones and artifact summary.

Status labels should be consistent:

- Not started.
- In progress.
- Complete.
- Blocked.
- Needs interpretation.
- Ready to submit.
- Submitted.

Progress should create accomplishment through evidence of work completed, not decorative rewards.

### Tutor Interaction Patterns

Tutor UX should communicate context, grounding, and uncertainty.

Pattern rules:
- Tutor panel should show current context: module, exercise, capstone step, or reference corpus.
- Tutor answers should include source/context cues when grounded in the controlled docs corpus.
- Unsupported answers should say that available materials do not support the answer.
- Learners should be able to rate or flag tutor responses.
- Tutor should preserve English technical terms while allowing Vietnamese explanation.
- Tutor loading states should appear immediately after question submission.

### Notebook Handoff Patterns

Notebook work should feel connected to the product even though execution happens outside the core web app.

Pattern rules:
- Notebook handoff should include objective, setup instructions, expected checkpoints, troubleshooting, and return action.
- Learners should know what to do before opening the notebook and what to record after returning.
- If setup fails, recovery guidance should be visible from the same context.
- Notebook completion should update exercise and capstone progress where relevant.

### Capstone Completion Patterns

Capstone UX should treat the final prototype as an artifact made of evidence.

Pattern rules:
- Capstone milestones should remain visible across the workspace.
- Each milestone should capture output or interpretation, not just completion.
- Artifact summary should require methods, results, threshold/metric rationale, limitations, and expert validation note.
- The interface should never imply the prototype is production-ready.
- Submitted artifact summaries should be reviewable by the product owner.

### Loading, Empty, and Error States

Loading states:
- Use skeleton or inline loading for dashboard and progress views.
- Use streaming or typing/loading indication for tutor responses.
- Preserve user input during long operations.

Empty states:
- Explain what belongs here and what action creates content.
- Avoid decorative empty states that do not help the learner move forward.

Error states:
- State what failed, whether progress was preserved, and what the learner can do next.
- For tutor failures, offer retry and continue-learning options.
- For notebook link issues, provide fallback instructions.

## Responsive Design & Accessibility

### Responsive Strategy

Learning AI Agent should use a desktop-first responsive strategy. The primary learning workspace depends on multi-panel layout: sidebar navigation, central learning content, and right-side tutor/capstone context. This experience works best on desktop and laptop screens.

Desktop strategy:
- Use the full app shell: left sidebar, main workspace, and right contextual panel.
- Keep module state, next step, tutor access, and capstone progress visible.
- Support focused lesson mode for long-form learning and notebook handoff.
- Use compact but readable layouts suitable for repeated professional use.

Tablet strategy:
- Collapse the right contextual panel into tabs, drawer, or stacked region.
- Keep module navigation accessible but reduce sidebar width or collapse it.
- Support reading, tutor chat, and progress review.
- Notebook work may still recommend desktop/laptop use.

Mobile strategy:
- Prioritize reading, tutor chat, progress review, and quick checkpoint review.
- Collapse sidebar navigation into a menu.
- Collapse right panel into tabs or a bottom sheet pattern.
- Do not require full notebook or capstone artifact work on mobile.
- Preserve clear "next step" and "resume learning" actions.

### Breakpoint Strategy

Recommended breakpoints:

- Mobile: 320px-767px.
- Tablet: 768px-1023px.
- Desktop: 1024px and above.
- Wide desktop: 1280px and above.

Layout behavior:

- Mobile: single-column layout with collapsible navigation and contextual panels.
- Tablet: two-region layout where contextual tools become tabs or drawers.
- Desktop: three-region app shell with sidebar, main content, and contextual panel.
- Wide desktop: maintain readable content width rather than stretching lesson text.

The product should be desktop-first in design priority while still usable on mobile for supported tasks.

### Accessibility Strategy

Target baseline: WCAG 2.1 AA-minded design for core flows.

Accessibility requirements:

- Normal text should meet 4.5:1 contrast where practical.
- UI state must not rely on color alone.
- All core controls must support keyboard navigation.
- Focus states must be visible and consistent.
- Tutor chat input, response feedback, checklist controls, tabs, dialogs, and navigation must have clear accessible labels.
- Touch targets on mobile and tablet should be at least 44px where practical.
- Lesson content should use readable font sizes and line heights.
- Bilingual Vietnamese-English text must remain readable and not overflow UI containers.
- Charts or model output visuals must include text interpretation prompts.
- Warning and uncertainty states must be distinguishable from errors and production alarms.

### Testing Strategy

Responsive testing should cover:

- Desktop Chrome, Edge, Firefox, and Safari.
- Tablet-width layouts for reading and tutor usage.
- Mobile-width layouts for reading, chat, and progress review.
- Long Vietnamese text and English technical terminology in headings, buttons, status labels, and tutor responses.
- Sidebar collapse, contextual panel collapse, and tab/drawer behavior.

Accessibility testing should cover:

- Keyboard-only navigation through the learner dashboard, module page, tutor panel, capstone checklist, and artifact summary form.
- Automated accessibility checks for contrast, labels, landmarks, and form fields.
- Screen reader spot checks for navigation structure, tutor response flow, and form validation.
- Color-blindness checks for progress, warning, error, and success states.
- Reduced-motion preference if animations are introduced.

### Implementation Guidelines

Responsive implementation:
- Use stable responsive layout primitives for sidebar, main workspace, and contextual panel.
- Use constrained readable widths for lesson content.
- Avoid text scaling by viewport width.
- Avoid layout shifts when progress labels, tutor states, or checklist states change.
- Use tabs, drawers, or stacked sections for mobile contextual tools.
- Keep mobile scope clear: reading, chat, and progress review are supported; full notebook/capstone work may be desktop-directed.

Accessibility implementation:
- Use semantic HTML landmarks for navigation, main content, aside/context panel, and forms.
- Use ARIA only where semantic HTML is insufficient.
- Provide visible focus indicators for all interactive controls.
- Ensure icon-only controls have accessible names and tooltips.
- Associate validation messages with their fields.
- Preserve user input during errors, loading states, and tutor failures.
- Provide text alternatives or interpretation prompts for any chart or visual output.
