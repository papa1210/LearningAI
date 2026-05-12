---
stepsCompleted:
  - step-01-init
  - step-02-discovery
  - step-02b-vision
  - step-02c-executive-summary
  - step-03-success
  - step-04-journeys
  - step-05-domain
  - step-06-innovation
  - step-07-project-type
  - step-08-scoping
  - step-09-functional
  - step-10-nonfunctional
  - step-11-polish
  - step-12-complete
inputDocuments:
  - "_bmad-output/planning-artifacts/product-brief-Learning AI Agent.md"
  - "_bmad-output/planning-artifacts/product-brief-Learning AI Agent-distillate.md"
documentCounts:
  productBriefs: 2
  research: 0
  brainstorming: 0
  projectDocs: 0
  projectContext: 0
workflowType: "prd"
classification:
  projectType: "web_app"
  domain: "edtech with energy/oil-gas and scientific/AI subject matter"
  complexity: "medium-high"
  projectContext: "greenfield"
releaseMode: "single-release"
---

# Product Requirements Document - Learning AI Agent

**Author:** Huu Tung
**Date:** 2026-05-11

## Executive Summary

Learning AI Agent is a guided web application that helps working professionals build practical AI/ML capability through a focused outcome: creating an anomaly detection prototype for production well time-series data. The product serves petroleum engineers, operations engineers, and Python-capable data analysts who need to apply AI to well behavior, sensor data, and predictive maintenance use cases without first navigating disconnected generic ML courses.

The MVP guides learners through a structured path from time-series fundamentals to classical anomaly detection, evaluation, and an introductory deep learning module. It uses Petrobras 3W as the default capstone dataset, notebook-guided exercises as the first implementation format, and bilingual Vietnamese-English support for both UI and AI tutor interactions. The AI tutor is grounded in the user's reference documents, enabling learners to ask questions against domain materials while progressing through the curriculum and prototype workflow.

The primary product outcome is not passive course completion. Success means the learner can produce a defensible prototype that prepares well time-series data, trains and compares anomaly detection methods, visualizes suspected anomalies, explains threshold and metric choices, and states operational limitations such as noisy sensors, false alarms, class imbalance, concept drift, and the need for expert validation.

### What Makes This Special

Learning AI Agent is differentiated by narrowing the learning experience to a high-value applied industrial AI use case. Instead of offering a broad AI course or open-ended chatbot, it creates a bridge from petroleum domain knowledge to executable AI practice. The user learns by building a production-well anomaly detection prototype, with guidance tied to actual datasets, technical vocabulary, domain documents, and operational interpretation.

The core insight is that petroleum professionals and data analysts do not need generic ML theory in isolation. They need a guided sequence that connects their existing knowledge of wells, sensors, maintenance, and production behavior to concrete anomaly detection workflows. This focus makes the product more actionable than general learning platforms and more approachable than research papers, notebooks, or scattered internal documents.

## Project Classification

- **Project Type:** Web application
- **Domain:** Edtech with energy/oil-gas and scientific AI/ML subject matter
- **Complexity:** Medium-high
- **Project Context:** Greenfield

## Success Criteria

### User Success

The product succeeds for users when they can move from guided learning to a working anomaly detection prototype for production well time-series data. Completion means the learner can prepare the Petrobras 3W dataset, train and compare anomaly detection methods, visualize anomaly scores and suspected events, and explain the operational meaning of model outputs.

Primary user success criteria:

- Learner completes the guided path from time-series fundamentals through anomaly detection model evaluation.
- Learner produces a notebook-based prototype using Petrobras 3W as the default dataset.
- Prototype compares at least two anomaly detection methods, such as Isolation Forest, Local Outlier Factor, One-Class SVM, Autoencoder, or LSTM Autoencoder.
- Learner explains threshold selection, precision, recall, F1-score, false positives, missed detections, and early warning tradeoffs in operational language.
- Learner identifies practical limitations including noisy sensors, insufficient labels, class imbalance, concept drift, and need for domain expert validation.
- Learner can ask the AI tutor questions in Vietnamese or English and receive document-grounded explanations that support the current module or exercise.

### Business Success

The MVP is successful if it validates that a focused, domain-specific AI learning assistant can help working professionals reach prototype completion faster than self-directed learning from scattered materials.

Initial business success criteria:

- Pilot cohort includes 5-10 working professionals from petroleum engineering, operations, or data analysis backgrounds.
- At least 60-70% of pilot learners complete the capstone anomaly detection prototype within 4-8 weeks.
- At least 70% of completing learners report that the guided path reduced confusion about what to learn next.
- At least 70% of completing learners report that the AI tutor helped connect ML concepts to production well anomaly detection.
- Product owner can use pilot feedback to decide whether to invest in growth features such as user data upload, richer dashboards, hosted notebooks, or team learning workflows.

### Technical Success

The MVP must reliably support guided learning, document-grounded tutoring, bilingual usage, and notebook-guided implementation without requiring a full in-browser notebook runtime.

Technical success criteria:

- The web app presents modules, lesson status, exercise status, and capstone progress clearly.
- The AI tutor can answer questions using supplied reference documents and should reference or cite source material when possible.
- The tutor supports bilingual Vietnamese-English interaction while preserving English technical terminology for ML concepts, datasets, and library names.
- Notebook-guided exercises are easy to open, follow, and connect back to the web app learning path.
- Petrobras 3W is documented as the default dataset, with clear setup guidance and learning tasks.
- The system avoids presenting anomaly detection output as operational truth; it frames results as learning/prototype evidence requiring expert validation.
- MVP avoids real-time monitoring, live industrial integrations, and production model deployment.

### Measurable Outcomes

The MVP should target the following measurable outcomes:

- 5-10 pilot learners onboarded.
- 60-70% capstone prototype completion within 4-8 weeks.
- Each completed prototype includes data preparation, at least two model runs, visualized anomaly scores, basic evaluation metrics, and written interpretation.
- Learners complete at least one exercise each for time-series fundamentals, classical anomaly detection, model evaluation, and capstone assembly.
- AI tutor interactions are useful enough that learners can continue exercises without leaving the product for basic conceptual clarification.
- No MVP learning flow requires unsupported manual workarounds beyond opening and running the guided notebook environment.

## Product Scope

### MVP - Minimum Viable Product

The MVP must prove that a guided, domain-specific AI learning assistant can take a working professional from fragmented knowledge to a prototype anomaly detector for production well data.

MVP scope includes:

- Web-based learning dashboard with module list, progress status, and capstone status.
- Guided curriculum for time-series data analysis and anomaly detection in production well contexts.
- AI tutor chat grounded in the user's reference documents.
- Bilingual Vietnamese-English UI and tutor support.
- Petrobras 3W as the default capstone dataset.
- Notebook-guided exercises for implementation practice.
- Model walkthroughs for statistical thresholds, Isolation Forest, Local Outlier Factor, One-Class SVM, and an introductory Autoencoder or LSTM Autoencoder.
- Capstone checklist covering data preparation, modeling, scoring, visualization, evaluation, and interpretation.
- Clear out-of-scope messaging that the prototype is for learning and decision support, not production operations.

### Growth Features (Post-MVP)

Growth features should increase practical value after the learning prototype path is validated.

Post-MVP candidates include:

- Upload and analyze user-provided sample well data.
- Richer model comparison dashboards.
- Hosted notebook or in-browser code execution.
- Cohort/team learning features for organizations.
- Admin tools for curriculum configuration and learner progress review.
- Expanded learning tracks for predictive maintenance, production forecasting, and equipment health monitoring.
- More formal assessment, certification, or completion evidence.

### Vision (Future)

The long-term vision is an industrial AI learning and prototyping platform. The first beachhead is anomaly detection for production wells, but the same pattern can expand to other applied AI workflows in oil and gas and industrial operations.

Future scope may include:

- Predictive maintenance learning tracks.
- Production optimization learning tracks.
- Root-cause analysis workflows.
- MLOps education for industrial time-series models.
- Integration-ready prototype workflows that prepare teams for later production monitoring systems.

## User Journeys

### Journey 1: Petroleum Engineer Builds First Anomaly Detection Prototype

Minh is a petroleum engineer who understands well behavior, production instability, and operational consequences, but he has limited confidence with machine learning. He has read scattered AI materials and internal documents, but he cannot yet translate those materials into a working anomaly detection workflow.

He enters Learning AI Agent with a clear goal: learn enough AI/ML to build a prototype that detects abnormal behavior in production well time-series data. The dashboard shows a guided path from time-series fundamentals to anomaly detection and capstone assembly. Instead of choosing from a broad course catalog, Minh sees the next concrete step and how it connects to his final prototype.

As he progresses, the AI tutor explains concepts in Vietnamese while preserving English technical terms such as Isolation Forest, Local Outlier Factor, threshold, precision, recall, and F1-score. When Minh asks why false positives matter in a well anomaly detection context, the tutor answers using the supplied reference documents and ties the concept to operational review and expert validation.

The critical value moment occurs during the capstone. Minh opens the notebook-guided Petrobras 3W exercise, prepares the data, runs two anomaly detection methods, and visualizes suspected abnormal periods. For the first time, he can connect a model score chart to a production well scenario. He completes the prototype with a written interpretation of model behavior, threshold tradeoffs, and limitations.

This journey reveals requirements for guided module progression, bilingual explanations, document-grounded tutor answers, Petrobras 3W notebook guidance, progress tracking, model comparison support, visualization prompts, and capstone completion criteria.

### Journey 2: Data Analyst Learns the Petroleum Context Behind the Data

Lan is a data analyst who can write Python and has used scikit-learn, but production wells are unfamiliar. She can train a model, but she does not know which signals are operationally meaningful, why early warning matters, or how to describe anomaly detection results to petroleum engineers.

She starts with the same guided path but moves faster through Python basics and model implementation. Her friction appears when the dataset introduces multivariate well signals and undesirable events. She asks the AI tutor what the variables might represent, what abnormal behavior means in a production context, and why model evaluation cannot be treated as a pure leaderboard exercise.

The tutor helps Lan connect sensor behavior, maintenance concerns, noisy data, false alarms, and domain expert validation. The learning path encourages her to write interpretations in operational language, not just report model metrics. When she compares LOF and Isolation Forest, she is prompted to explain which tradeoffs matter for a well anomaly detection prototype.

The value moment comes when Lan can explain her notebook results to a petroleum engineer in terms they both understand. She still uses Python and ML concepts, but her output is no longer domain-blind. She can describe what the prototype does, what it does not prove, and why expert validation remains necessary.

This journey reveals requirements for adaptive learning paths, optional skipping of fundamentals, domain glossary support, dataset explanation, model interpretation guidance, bilingual technical vocabulary, and prompts that require operational interpretation.

### Journey 3: Learner Gets Stuck and Recovers Without Dropping Out

A learner reaches the capstone but gets blocked. The notebook environment fails, the Petrobras 3W data structure is confusing, or the learner does not understand why a model flags too many points as anomalous. Without support, this is the point where self-directed learners usually abandon the effort and return to scattered web searches.

Learning AI Agent detects the learner's current module and exercise context. The learner asks the tutor for help in Vietnamese: why the model output looks wrong, why precision and recall conflict, or how to interpret threshold changes. The tutor responds with step-by-step troubleshooting tied to the current exercise and source materials. It does not claim the model is correct; it helps the learner reason through data quality, threshold selection, evaluation, and operational uncertainty.

If the issue is conceptual, the tutor links back to the relevant module. If the issue is implementation-related, the exercise gives notebook setup guidance, expected checkpoints, and recovery instructions. If the issue is interpretation-related, the capstone checklist reminds the learner to document limitations and expert validation needs.

The value moment is recovery. The learner does not need to leave the product, restart the course, or ask an external expert for every blocker. They can continue toward prototype completion with enough support to learn from the failure.

This journey reveals requirements for context-aware tutor state, exercise-specific help, troubleshooting content, notebook setup guidance, checkpoint validation, fallback explanations, and non-production safety framing.

### Journey 4: Product Owner Reviews Pilot Learning Outcomes

Huu Tung is the product owner running the first pilot cohort. He needs to know whether the MVP actually helps working professionals build prototype capability, not just whether they opened lessons. His question is practical: should the product receive more investment after the pilot?

He opens the admin or owner view and checks cohort progress. The most important signals are capstone completion, exercise progress, tutor usage patterns, and learner feedback about confusion reduction. He reviews whether petroleum engineers and data analysts both reach the prototype milestone, where they get stuck, and whether the tutor materially helps them recover.

After the pilot, he reviews completed prototypes and learner feedback. If 60-70% of learners complete the capstone within 4-8 weeks and can explain their results, the MVP has validated its core learning promise. If users stall in notebook setup, domain interpretation, or tutor reliability, those become the next product priorities.

The value moment is decision clarity. The product owner can decide whether to invest next in user data upload, richer dashboards, hosted notebooks, cohort features, or expanded industrial AI learning tracks.

This journey reveals requirements for pilot progress tracking, completion analytics, learner feedback collection, capstone review status, cohort-level reporting, and a clear distinction between MVP validation metrics and future growth metrics.

### Journey Requirements Summary

The journeys reveal the following required capability areas:

- Guided curriculum progression from time-series fundamentals to capstone prototype.
- Learner profile awareness for petroleum engineers and Python-capable data analysts.
- Bilingual Vietnamese-English UI and tutor interactions.
- AI tutor grounded in supplied reference documents.
- Context-aware tutor behavior based on current module, exercise, and capstone state.
- Petrobras 3W default dataset onboarding and explanation.
- Notebook-guided exercises with setup instructions and recovery checkpoints.
- Model comparison workflow for at least two anomaly detection methods.
- Visualization and interpretation prompts for anomaly scores and suspected events.
- Capstone checklist covering data preparation, modeling, scoring, evaluation, visualization, interpretation, and limitations.
- Progress tracking for lessons, exercises, and capstone completion.
- Pilot/cohort reporting for product owner evaluation.
- Feedback collection to identify blockers and prioritize post-MVP improvements.

## Domain-Specific Requirements

### Compliance & Regulatory

- The MVP must clearly state that all anomaly detection outputs are for learning, prototype development, and decision-support education only.
- The MVP must not present model outputs as production alarms, field instructions, safety recommendations, or operational decisions.
- The MVP must not integrate with live SCADA, historian, production databases, or real-time sensor systems.
- The product must respect data-use and copyright constraints for controlled reference documents, internal reference materials, and Petrobras 3W dataset usage.
- If used in an organizational pilot, the product must protect learner progress data, controlled reference documents, and tutor interaction history according to basic privacy and access expectations.
- Any generated interpretation of well anomalies must include uncertainty and remind learners that expert validation is required.

### Technical Constraints

- The AI tutor must provide document-grounded answers when responding to questions about indexed reference materials.
- The tutor should cite or reference source material when possible, especially for technical explanations, dataset interpretation, and domain-specific claims.
- If the answer is not supported by available documents or configured knowledge, the tutor should say so instead of fabricating.
- The tutor must support Vietnamese-English interaction while preserving standard English technical terms such as anomaly detection, time series, Isolation Forest, Local Outlier Factor, One-Class SVM, Autoencoder, LSTM Autoencoder, precision, recall, F1-score, threshold, and concept drift.
- Notebook-guided exercises must be reproducible for learners with basic Python capability.
- Exercises must provide setup guidance, expected checkpoints, and troubleshooting support for common blockers.
- Learning content must distinguish between dataset labels, model predictions, anomaly scores, thresholds, and operational interpretations.

### Integration Requirements

- MVP must support indexing the existing local `docs` reference folder for tutor grounding.
- Petrobras 3W must be treated as the default capstone dataset, with clear setup instructions and learning tasks.
- Notebook-guided exercises must connect back to the web app through progress tracking, checklist completion, or manual completion confirmation.
- MVP must not require live industrial system integrations.
- MVP must not require automated model deployment, MLOps pipelines, or production monitoring infrastructure.

### Risk Mitigations

- To reduce misuse risk, the product must consistently frame anomaly detection outputs as prototype evidence rather than operational truth.
- To reduce hallucination risk, the tutor must prefer source-grounded answers and acknowledge when provided materials do not contain enough information.
- To reduce learning failure risk, each technical exercise must include recovery guidance for notebook setup, dataset loading, metric interpretation, and threshold tuning.
- To reduce domain misunderstanding, the curriculum must teach common limitations: noisy sensors, missing labels, class imbalance, false positives, missed detections, concept drift, and need for expert review.
- To reduce scope creep, MVP requirements must exclude real-time monitoring, live data integration, and production deployment.

## Innovation & Novel Patterns

### Detected Innovation Areas

Learning AI Agent is not based on a novel anomaly detection algorithm. Its innovation is the learning interaction pattern: a guided industrial AI learning path where the AI tutor understands the learner's module, source documents, notebook exercise, dataset context, and capstone prototype state.

Detected innovation areas:

- Domain-specific AI tutoring for production-well anomaly detection rather than generic AI/ML education.
- Bilingual Vietnamese-English learning support that preserves standard English ML terminology.
- Document-grounded explanations tied to the user's local reference materials.
- Petrobras 3W as the default capstone dataset and organizing spine for applied learning.
- Notebook-guided implementation that connects lessons, tutor help, and prototype completion.

### Market Context & Competitive Landscape

The product competes indirectly with generic ML courses, generic AI tutors, standalone notebooks, research papers, and internal training materials. Those alternatives may teach parts of the problem, but they do not combine petroleum domain framing, bilingual tutor support, document-grounded explanations, and a capstone prototype path around production-well anomaly detection.

The competitive angle is focus and execution. The product should not claim to invent anomaly detection. It should claim to reduce the gap between domain knowledge and applied AI prototype capability for working professionals.

### Validation Approach

The innovation should be validated through the first pilot cohort:

- Compare learner confidence and prototype completion before and after the guided path.
- Track whether learners use tutor interactions to recover from blockers.
- Measure whether learners complete the Petrobras 3W capstone within 4-8 weeks.
- Review whether completed prototypes include operational interpretation, not only model outputs.
- Collect feedback on whether bilingual explanations and document-grounded answers reduce confusion.

### Risk Mitigation

- If document-grounded tutoring is unreliable, reduce MVP scope to curated lessons plus limited source-aware Q&A before expanding tutor autonomy.
- If notebook-guided exercises create too much setup friction, provide a Colab-first or hosted-notebook fallback.
- If learners treat model outputs as operational recommendations, strengthen disclaimers, safety framing, and required interpretation prompts.
- If the domain-specific path is too narrow for some learners, keep post-MVP expansion tracks separate from the initial well anomaly detection focus.

## Web App Specific Requirements

### Project-Type Overview

Learning AI Agent is a single-page web application for guided learning, AI tutor interaction, progress tracking, and capstone prototype support. The MVP is optimized for desktop-first learning because notebook-guided exercises and dataset work are expected to happen on a desktop or laptop. The interface should remain responsive enough for reading lessons, reviewing progress, and using tutor chat on smaller screens.

The application is not a public marketing website, real-time industrial dashboard, or production monitoring system. It is a guided learning workspace for a pilot cohort.

### Technical Architecture Considerations

- The MVP should use a SPA architecture for a smooth learner dashboard, module navigation, tutor chat, and capstone checklist experience.
- The system should support modern desktop browsers first: Chrome, Edge, Firefox, and Safari.
- Mobile responsiveness should support reading, chat, and progress review, but notebook execution and capstone work may be desktop-first.
- SEO is not a priority for MVP because the initial product is a guided pilot learning application rather than a public content site.
- The application does not require industrial real-time data streaming, live sensor updates, SCADA integration, historian integration, or production alerting.
- Interactive updates are limited to ordinary web app behavior such as chat responses, progress updates, lesson state changes, and checklist completion.

### Browser Matrix

MVP browser support:

- Chrome: latest stable desktop version.
- Microsoft Edge: latest stable desktop version.
- Firefox: latest stable desktop version.
- Safari: latest stable desktop version.
- Mobile browsers: usable for reading, tutor chat, and progress review; not required to support full capstone notebook work.

### Responsive Design

- Desktop and laptop layouts are the primary design target.
- The learner dashboard, lesson pages, tutor chat, and capstone checklist must be usable at common desktop widths.
- Mobile layouts should prioritize reading, chat, and progress review.
- Notebook-guided work may direct users to a desktop/laptop environment.
- UI must avoid dense layouts that make bilingual content or technical terminology hard to read.

### Performance Targets

- Lesson pages and dashboard views should load quickly enough to keep the learning flow uninterrupted.
- Tutor interactions should feel responsive for normal learning use; long-running answer generation should show loading state and preserve user context.
- Progress updates and checklist changes should persist reliably.
- Document-grounded tutor retrieval should prioritize answer quality and source grounding over unsafe speed.
- The app should avoid blocking learners with heavy client-side processing for dataset or model execution in MVP.

### SEO Strategy

- SEO is out of scope for MVP.
- Public landing pages, marketing pages, and content indexing may be considered post-MVP.
- MVP navigation and content structure should be built for learner usability, not search ranking.

### Accessibility Level

- MVP should follow baseline WCAG-minded accessibility practices.
- Core flows should support keyboard navigation, visible focus states, semantic structure, readable contrast, and clear form labels.
- Tutor chat, module navigation, progress indicators, and checklist controls should be understandable without relying only on color.
- Bilingual Vietnamese-English content should use readable typography and avoid cramped layouts.
- Charts and visualizations used in exercises should include textual interpretation prompts so learners do not rely only on visual inspection.

## Project Scoping

### Strategy & Philosophy

**Approach:** Single-release MVP.

The MVP should prove that a focused, domain-specific AI learning assistant can help working professionals complete a production-well anomaly detection prototype faster and with less confusion than self-directed learning from scattered materials. The release should prioritize validated learning, prototype completion, and tutor usefulness over broad platform breadth.

The MVP is not a production monitoring system, enterprise LMS, hosted notebook platform, or general AI course marketplace. It is a guided learning workspace for a pilot cohort.

**Resource Requirements:** The MVP requires capability across product, learning design, web application development, AI/RAG implementation, and applied ML curriculum design. A lean team should include product/PM ownership, full-stack web development, AI/RAG engineering, and subject matter review for time-series anomaly detection and petroleum operations.

### Complete Feature Set

**Core User Journeys Supported:**

- Petroleum engineer builds first anomaly detection prototype.
- Data analyst learns petroleum context behind the dataset and model outputs.
- Learner gets stuck during notebook/data/model interpretation and recovers with tutor help.
- Product owner reviews pilot learning outcomes and decides whether to invest further.

**Must-Have Capabilities:**

- Web-based learner dashboard with module list, progress status, and capstone status.
- Guided curriculum from time-series fundamentals to anomaly detection prototype completion.
- Bilingual Vietnamese-English UI and tutor interaction support.
- AI tutor chat grounded in supplied/local reference documents.
- Tutor awareness of current module, exercise, and capstone context.
- Petrobras 3W default dataset onboarding and explanation.
- Notebook-guided exercises for implementation practice.
- Exercise setup guidance, expected checkpoints, and troubleshooting support.
- Model walkthroughs for statistical thresholds, Isolation Forest, Local Outlier Factor, One-Class SVM, and introductory Autoencoder or LSTM Autoencoder concepts.
- Capstone checklist covering data preparation, model training, scoring, visualization, evaluation, interpretation, limitations, and expert validation.
- Progress tracking for lessons, exercises, and capstone completion.
- Pilot/cohort reporting for product owner review.
- Clear safety and scope messaging that anomaly detection outputs are learning/prototype evidence, not production alarms or operational instructions.

**Nice-to-Have Capabilities:**

- Upload and analyze user-provided sample well data.
- Richer model comparison dashboards.
- Hosted notebook or in-browser code execution.
- Team/cohort learning management features beyond pilot progress visibility.
- Admin tools for curriculum editing and content management.
- Formal assessments, certificates, or completion evidence.
- Public landing pages, SEO-oriented content, and marketing flows.
- Expanded tracks for predictive maintenance, production forecasting, equipment health monitoring, root-cause analysis, and MLOps.

### Risk Mitigation Strategy

**Technical Risks:**

The highest technical risks are document-grounded tutor reliability, notebook setup friction, and learner confusion around model interpretation. The MVP should mitigate these risks by keeping the tutor source-grounded, using controlled reference materials, providing expected exercise checkpoints, and requiring learners to document limitations and expert validation needs.

**Market Risks:**

The main market risk is that learners may still fail to complete the capstone or may prefer generic courses and external notebooks. The MVP should de-risk this through a pilot cohort, completion tracking, learner feedback, and clear measurement of whether the guided path reduces confusion and improves prototype completion.

**Resource Risks:**

The MVP can become too large if it expands into production monitoring, hosted notebooks, user data ingestion, or enterprise LMS features. The release must hold the boundary around guided learning, document-grounded tutor support, Petrobras 3W, notebook-guided exercises, and pilot progress tracking. If resources are constrained, the first simplification should be limiting document ingestion to a controlled `docs` corpus before supporting arbitrary uploads.

## Functional Requirements

### Learner Onboarding and Profile Context

- FR1: Learners can start the MVP learning experience as a pilot participant.
- FR2: Learners can identify their background as petroleum/operations engineer, Python-capable data analyst, or other relevant professional profile.
- FR3: Learners can select a preferred interaction language for the UI and tutor experience.
- FR4: Learners can view the purpose, boundaries, and expected outcome of the MVP before beginning the learning path.
- FR5: Learners can see that the target outcome is a prototype anomaly detector for production well time-series data.

### Guided Curriculum and Progress Tracking

- FR6: Learners can view a guided curriculum from time-series fundamentals through anomaly detection prototype completion.
- FR7: Learners can view modules, lessons, exercises, and capstone tasks in a structured sequence.
- FR8: Learners can track completion status for lessons, exercises, and capstone tasks.
- FR9: Learners can resume from their last known learning position.
- FR10: Learners can distinguish required MVP learning steps from optional enrichment content.
- FR11: Learners can access explanations that connect ML concepts to production well and sensor-data contexts.
- FR12: Learners can receive prompts that require them to interpret model outputs in operational language.
- FR13: Learners can view prerequisite expectations for each module or exercise.
- FR14: Learners can understand why each module is required for the final capstone prototype.

### AI Tutor and Document-Grounded Q&A

- FR15: Learners can ask the AI tutor questions during lessons, exercises, and capstone work.
- FR16: Learners can ask questions in Vietnamese or English.
- FR17: The AI tutor can answer using controlled indexed reference materials from the existing `docs` corpus.
- FR18: The AI tutor can reference source materials when answering document-grounded questions.
- FR19: The AI tutor can acknowledge when available materials do not support a requested answer.
- FR20: The AI tutor can use the learner's current module, exercise, or capstone context when providing help.
- FR21: The AI tutor can explain anomaly detection concepts while preserving standard English technical terminology.
- FR22: The AI tutor can provide troubleshooting guidance for common learning blockers.
- FR23: The AI tutor can reinforce that prototype outputs require expert validation and are not operational instructions.
- FR24: Learners can rate or flag AI tutor responses for usefulness, clarity, or suspected unsupported claims.
- FR25: Product owners can review tutor feedback signals to identify grounding, clarity, or curriculum gaps.

### Document and Learning Resource Management

- FR26: The system can index a controlled set of reference documents from the existing `docs` corpus for tutor grounding.
- FR27: Learners can see the controlled reference corpus used for tutor grounding and can identify when a tutor answer is based on that corpus.
- FR28: Learners can access curated learning resources associated with each module.
- FR29: Product owners can update the controlled reference corpus outside the learner-facing flow.
- FR30: The system can distinguish curriculum content from reference documents used for tutor grounding.

### Notebook-Guided Exercises

- FR31: Learners can access notebook-guided exercises from relevant curriculum modules.
- FR32: Learners can see setup instructions for each notebook-guided exercise.
- FR33: Learners can see expected checkpoints for exercise completion.
- FR34: Learners can mark notebook-guided exercises as complete.
- FR35: Learners can access troubleshooting guidance for notebook setup, dataset loading, model execution, and metric interpretation.
- FR36: Learners can connect each exercise to the concept or prototype capability it supports.

### Petrobras 3W Capstone Prototype Workflow

- FR37: Learners can access Petrobras 3W as the default capstone dataset path.
- FR38: Learners can follow a capstone checklist for data preparation, model training, anomaly scoring, visualization, evaluation, interpretation, and limitations.
- FR39: Learners can compare at least two anomaly detection methods within the capstone workflow.
- FR40: Learners can document threshold choices, evaluation metrics, and tradeoffs.
- FR41: Learners can document observed limitations such as noisy sensors, missing labels, class imbalance, false positives, missed detections, and concept drift.
- FR42: Learners can record a final capstone interpretation that explains what the prototype shows and what it does not prove.
- FR43: Learners can see capstone completion status separately from lesson completion status.
- FR44: Learners can record or submit a final capstone artifact summary that includes model methods, results, interpretation, and limitations.
- FR45: Product owners can review submitted capstone artifact summaries for pilot validation.

### Bilingual Learning Support

- FR46: Learners can use Vietnamese and English across the learning experience.
- FR47: The system can preserve English technical terms while providing Vietnamese explanations.
- FR48: Learners can switch or mix Vietnamese and English in tutor interactions.
- FR49: Curriculum content can include bilingual terminology support for key AI/ML and petroleum-domain terms.
- FR50: The product can support bilingual content presentation without requiring separate learning paths.

### Pilot, Cohort, and Feedback Review

- FR51: Product owners can view pilot learner progress across modules, exercises, and capstone completion.
- FR52: Product owners can identify where learners commonly stall or drop off.
- FR53: Product owners can review pilot-level capstone completion signals.
- FR54: Learners can provide feedback on confusion, tutor usefulness, curriculum usefulness, and capstone difficulty.
- FR55: Product owners can review learner feedback to inform post-MVP investment decisions.
- FR56: Product owners can distinguish MVP validation metrics from post-MVP growth ideas.
- FR57: The system can distinguish learner capabilities from product owner pilot review capabilities.

### Safety, Scope, and Interpretation Guardrails

- FR58: Learners can see clear messaging that anomaly detection outputs are for learning and prototype development only.
- FR59: The system can prevent MVP flows from implying real-time monitoring, production alarms, or operational decision authority.
- FR60: The learning path can require learners to identify uncertainty and expert validation needs in capstone interpretation.
- FR61: The system can present scope boundaries for excluded capabilities such as SCADA integration, historian integration, live production data, automated deployment, and production monitoring.
- FR62: The product can keep arbitrary user document upload and user well-data upload outside the required MVP learner flow.

## Non-Functional Requirements

### Performance

- Dashboard, lesson navigation, progress updates, and checklist interactions should complete within approximately 2 seconds under expected pilot load.
- Tutor chat should show an immediate loading or streaming state after the learner submits a question.
- Tutor responses may take longer than normal UI actions when document retrieval or reasoning is required, but the learner must receive clear feedback that the request is being processed.
- The web app should avoid heavy client-side dataset processing or model execution in MVP; notebook-guided computation should happen outside the core web UI.
- Progress and checklist updates should persist without requiring page reloads or repeated manual entry.

### Security & Privacy

- Learner progress, profile information, tutor history, feedback, and capstone artifact summaries must be protected from unauthorized access.
- Product owner review capabilities must be separated from learner-facing capabilities.
- Controlled reference documents used for tutor grounding must not be exposed beyond intended learner/tutor use.
- The system must avoid sending or exposing sensitive internal documents beyond the configured tutor-grounding workflow.
- If deployed for an organizational pilot, access should be limited to authorized pilot users.
- The product must not require live production data, SCADA credentials, historian access, or operational system credentials.

### Reliability

- Learner progress, exercise completion, capstone checklist state, feedback, and capstone artifact summaries should be persisted reliably.
- A learner should be able to resume learning after browser refresh, logout/login, or short interruption without losing completed progress.
- Tutor failures should fail gracefully with a clear message and should not corrupt learner progress or capstone state.
- The system should preserve the distinction between completed, in-progress, and not-started learning items.
- The pilot owner should be able to review progress and completion signals without manual reconstruction from raw logs.

### Accessibility

- Core learner flows should follow baseline WCAG-minded accessibility practices.
- The app should support keyboard navigation for module navigation, tutor chat, progress controls, and checklist controls.
- Interactive elements should have visible focus states and clear labels.
- The UI should not rely only on color to communicate progress, warnings, completion, or model interpretation status.
- Text contrast and typography should support bilingual Vietnamese-English content and technical terminology.
- Charts or visualizations referenced in learning exercises should include textual interpretation prompts.

### AI Quality & Grounding

- Tutor answers about reference materials should be grounded in the controlled indexed `docs` corpus when relevant.
- Tutor answers should cite or reference source materials when possible.
- The tutor should explicitly acknowledge when the available reference corpus does not support a requested answer.
- The tutor should preserve uncertainty when explaining anomaly detection results, model outputs, and operational interpretations.
- The tutor must not present prototype outputs as production alarms, safety recommendations, or operational instructions.
- Tutor responses should preserve standard English technical terminology while supporting Vietnamese explanations.
- Learners should be able to flag responses that appear unclear, unhelpful, or unsupported.

### Maintainability

- Curriculum content, module metadata, exercise links, glossary terms, and reference corpus metadata should be structured so they can be updated without major application changes.
- The controlled `docs` corpus should be updateable by the product owner or maintainer through an agreed operational process.
- Functional areas should remain separable enough that post-MVP capabilities such as user document upload, hosted notebooks, or richer dashboards can be added without rewriting the core learning flow.
- The product should maintain clear separation between learner content, reference corpus content, tutor behavior rules, and pilot reporting data.

### Scalability

- MVP should support the initial pilot cohort of 5-10 learners.
- The system should be designed with a path to small cohort usage beyond the first pilot without changing the product model.
- The MVP does not need enterprise-scale multi-tenant architecture, but it should avoid assumptions that prevent future cohort or organization-level expansion.
- Tutor and document-grounding usage should be monitored enough to identify bottlenecks during the pilot.

### Integration

- MVP integrations should be limited to controlled reference corpus indexing, notebook links or notebook guidance, and internal product data needed for progress tracking.
- MVP must not depend on live SCADA, historian, production databases, real-time sensor streams, or automated model deployment systems.
- Notebook-guided exercises should provide clear handoff between the web app and the external/local notebook environment.
