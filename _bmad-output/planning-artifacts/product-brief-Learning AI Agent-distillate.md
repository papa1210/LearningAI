---
title: "Product Brief Distillate: Learning AI Agent"
type: llm-distillate
source: "product-brief-Learning AI Agent.md"
created: "2026-05-11T00:00:00+07:00"
purpose: "Token-efficient context for downstream PRD creation"
---

# Product Brief Distillate: Learning AI Agent

## Product Intent

- Build a web-based personal learning assistant for working professionals learning AI/ML through a specific applied outcome: anomaly detection for production well time-series data.
- Primary learning domain is time-series data analysis and anomaly detection algorithms for detecting abnormal behavior in production wells.
- MVP should be a guided learning product, not a generic open-ended AI chat tool and not a production monitoring platform.
- Core success outcome: learner creates a working prototype anomaly detector for well data.

## Target Users

- Petroleum engineers and operations engineers who understand well behavior, maintenance impact, and production context but are new to ML.
- Data analysts who know basic Python but need oil-and-gas domain framing, sensor interpretation, and guided anomaly detection workflows.
- Secondary users may include technical leads or innovation teams responsible for upskilling staff before production AI initiatives.

## MVP Scope Signals

- Include a structured guided learning path from time-series fundamentals to anomaly detection prototype.
- Include AI tutor chat grounded in user-provided reference documents from MVP.
- Use Petrobras 3W as the default capstone dataset.
- Use notebook-guided exercises first; do not build a full in-browser coding runtime for MVP.
- UI and tutor should support bilingual Vietnamese-English usage.
- Teach English technical vocabulary while allowing Vietnamese explanations and interactions.
- Include model path: statistical thresholds, Isolation Forest, Local Outlier Factor, One-Class SVM, then introductory Autoencoder or LSTM Autoencoder.
- Include prototype checklist covering data preparation, feature/window creation, model training, anomaly scoring, visualization, evaluation, and operational interpretation.

## Out of Scope for MVP

- Real-time production monitoring.
- Integration with live SCADA, historian, or production systems.
- Enterprise authentication and role-based administration.
- Automated deployment of models into operations.
- Full MLOps lifecycle management.
- Broad AI learning paths unrelated to production well anomaly detection.
- Full browser-based notebook/runtime environment.

## Technical Context

- Product should likely need retrieval over the local `docs` folder or controlled document uploads so the AI tutor can answer from supplied materials.
- AI tutor needs awareness of current module, learner progress, active exercise, and capstone state.
- Notebook-guided format can use external/local notebooks while the web app manages curriculum, explanations, progress, tutor support, and prototype checklist.
- Petrobras 3W is a strong default dataset because it contains realistic multivariate time-series data and undesirable events in offshore oil wells.
- Classical anomaly detection should precede deep learning because it is easier to explain, debug, and benchmark for learners.

## Reference Inputs

- Local docs include Vietnamese materials on industrial maintenance, time-series anomaly detection, ML algorithms for early anomaly detection, Python fundamentals, and sensor anomaly detection.
- A local document on ML for early anomaly detection discusses predictive maintenance, gas compressor monitoring, LSTM-based autoencoder, MAE reconstruction error, threshold optimization, F-score, and early warning behavior.
- Web research sources used:
  - Petrobras 3W GitHub repository for public offshore oil well anomaly dataset and toolkit.
  - Nature Scientific Data 2026 article on 3W Dataset 2.0.0.
  - Springer 2024 comparative study of one-class classifiers on oil-producing well multivariate time series.
  - scikit-learn documentation for novelty and outlier detection methods.

## Competitive and Learning Positioning

- Competes indirectly with generic ML courses, generic AI tutors, notebooks, and scattered internal documents.
- Differentiation is the combination of guided learning path, oil-and-gas domain context, document-grounded AI tutor, and capstone prototype outcome.
- Positioning should emphasize learning-by-building rather than passive course completion.

## Success Criteria

- Learner completes guided path and builds an anomaly detection prototype using Petrobras 3W.
- Prototype compares at least two anomaly detection methods.
- Learner can explain threshold choice, precision, recall, F1-score, false positives, missed detections, and early warning implications.
- Learner produces charts showing time-series signals, anomaly scores, suspected anomaly periods, and model comparison.
- Learner can state limitations including noisy sensors, insufficient labels, class imbalance, concept drift, and need for expert validation.

## Open Questions for PRD

- What exact learner persona should be prioritized first: petroleum engineer new to ML, or Python-capable data analyst new to petroleum domain?
- Which notebook environment should MVP assume: Jupyter local, Google Colab, hosted notebooks, or downloadable notebooks?
- What level of math should be included for petroleum engineers new to ML?
- How should the tutor cite or reference answers from uploaded/local documents?
- What is the minimal document ingestion scope: fixed `docs` folder indexing, upload PDFs/DOCX, or both?
