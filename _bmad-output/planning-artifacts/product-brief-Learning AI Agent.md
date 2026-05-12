---
title: "Product Brief: Learning AI Agent"
status: "complete"
created: "2026-05-11T00:00:00+07:00"
updated: "2026-05-11T00:00:00+07:00"
inputs:
  - "docs/Tai lieu co ban/1. Thong ke cac hoat dong bao duong trong cong nghiep.docx"
  - "docs/Tai lieu co ban/2. Nghien cuu ve phat hien bat thuong doi voi du lieu time serrial.docx"
  - "docs/Tai lieu co ban/3. Xay dung thuat toan cho ML de du bao som bat thuong (Anomaly Detection).docx"
  - "docs/Tai lieu co ban/8. Sensor Anomaly Detection.pdf"
  - "Petrobras 3W Dataset"
  - "Springer 2024 oil-producing wells anomaly detection comparison"
  - "scikit-learn novelty and outlier detection documentation"
---

# Product Brief: Learning AI Agent

## Executive Summary

Learning AI Agent is a guided web-based learning assistant for working professionals who need to build practical AI/ML capability in time-series anomaly detection for production wells. The product focuses on a concrete professional outcome: helping petroleum engineers, operations engineers, and Python-capable data analysts learn enough time-series analysis, anomaly detection, and model evaluation to create a working prototype for detecting anomalies in well production data.

The current learning path for this audience is fragmented. Foundational ML books explain algorithms but rarely connect them to well operations. Petroleum domain documents describe maintenance, production behavior, and abnormal events but usually do not translate that knowledge into executable ML workflows. Generic AI tutors can answer questions, but they do not enforce a coherent path from concepts to applied prototype. Learning AI Agent closes that gap by combining structured curriculum, domain-specific documents, AI tutor chat, and hands-on guided milestones inside one web application.

The timing is strong because predictive maintenance and abnormal event management in oil and gas are increasingly data-driven, and public datasets such as Petrobras 3W have made realistic multivariate well time-series data available for learning and experimentation. The first version should not try to become a full production monitoring platform. It should help a professional learner move from low ML confidence to a defensible prototype that detects anomalies, explains model behavior, and frames results in operational terms.

## The Problem

Working professionals in petroleum operations and data teams need to apply AI to real operational problems, but the learning bridge between theory and field use is weak. A petroleum engineer may understand pressures, temperatures, flow instability, production losses, and maintenance impact, but lack the ML workflow needed to clean sensor data, create features, train anomaly detectors, choose thresholds, and evaluate false alarms. A data analyst may know Python basics, but lack the domain context to understand which signals matter and why early warning matters operationally.

Today these users typically rely on disconnected materials: ML textbooks, Python tutorials, internal documents, research papers, notebooks, slide decks, and ad hoc ChatGPT conversations. This creates several issues:

- They spend too much time deciding what to learn next instead of building competence.
- They struggle to connect algorithms such as Isolation Forest, LOF, One-Class SVM, Autoencoders, and LSTM Autoencoders to well production data.
- They lack guided practice on realistic multivariate time-series datasets.
- They may build models without understanding operational tradeoffs such as false positives, missed detections, threshold selection, and early warning time.

The result is slow adoption of AI for anomaly detection despite clear operational value in reducing production disruption, maintenance cost, and safety risk.

## The Solution

Learning AI Agent is a web application that guides users through a domain-specific learning journey for time-series anomaly detection in production wells. It combines four core experiences:

- A structured learning path that starts with time-series fundamentals and progresses through classical anomaly detection, model evaluation, and deep learning approaches.
- An AI tutor chat that can answer questions against the user's reference documents and selected public resources.
- Hands-on exercises that move from concept checks to notebook-style implementation tasks.
- A capstone workflow where the learner builds a prototype anomaly detector for well production data, using Petrobras 3W as the default dataset.

The MVP should guide learners through a practical sequence:

1. Understand time-series data in industrial and well-operation contexts.
2. Learn anomaly types, sensor behavior, normal vs abnormal states, and concept drift.
3. Build baseline detection with statistical rules and thresholding.
4. Implement classical ML methods such as Isolation Forest, Local Outlier Factor, and One-Class SVM.
5. Evaluate detection quality using precision, recall, F1-score, false positive rate, and early warning behavior.
6. Explore LSTM Autoencoder or Autoencoder approaches as an advanced module.
7. Produce a final prototype with explanation, charts, model comparison, and operational interpretation.

## What Makes This Different

Learning AI Agent is not a generic AI course platform. Its value comes from narrowing the learning objective to one high-value applied outcome: anomaly detection for well production time-series data. That focus allows the product to use petroleum examples, operational language, real datasets, and specific model tradeoffs instead of generic ML exercises.

The differentiators are:

- Domain-specific learning: Lessons are framed around production wells, sensors, maintenance, abnormal events, and operational impact.
- Guided path instead of open-ended chat: The assistant recommends what to learn next and tracks progress toward a prototype.
- Document-grounded tutoring: The AI tutor can use the user's local reference documents as learning context from MVP.
- Practical model ladder: Learners start with interpretable baselines and classical methods before moving into LSTM/Autoencoder models.
- Capstone orientation: Success is measured by whether the learner can create a working prototype, not by passive course completion.

## Who This Serves

The primary users are working professionals who need applied AI capability but cannot spend months translating general ML content into their operational domain.

The first user group is petroleum engineers and operations engineers who understand well behavior but are new to ML. They need plain-language explanations, visual examples, guided exercises, and help connecting model outputs to field decisions.

The second user group is data analysts with basic Python skills. They need domain framing, curated datasets, feature ideas, evaluation guidance, and examples of how anomaly detection supports production and maintenance workflows.

Secondary users may include technical leads or innovation teams who want a repeatable learning path for upskilling staff before investing in production-grade AI monitoring systems.

## Success Criteria

The product is working if learners can move from guided learning to a credible prototype. Early success should be measured with practical signals:

- A learner completes the guided path and builds at least one anomaly detection prototype for well time-series data.
- The prototype compares at least two methods, such as LOF and Isolation Forest, or a classical method and an Autoencoder.
- The learner can explain model behavior, threshold choice, and evaluation metrics in operational terms.
- The learner can generate charts that show normal periods, suspected anomalies, and model scores over time.
- The learner can identify limitations such as noisy sensors, class imbalance, concept drift, false alarms, and insufficient labels.
- The AI tutor answers document-grounded questions accurately enough to reduce context-switching across books, notes, papers, and web search.

For the MVP, the most important outcome metric is prototype completion, not daily engagement.

## MVP Scope

The first version should include:

- Web-based learning dashboard with modules, progress, and capstone status.
- Curated learning path for time-series anomaly detection in production wells.
- AI tutor chat grounded in the user's reference documents.
- Document ingestion for the existing `docs` folder or a small controlled upload flow.
- Guided exercises with Python-oriented examples and explanations.
- Dataset guidance using public well anomaly data such as Petrobras 3W.
- Notebook-guided exercises that help learners work through implementation step by step before the app needs a full in-browser coding runtime.
- Bilingual Vietnamese-English UI and tutor support, so users can learn concepts in Vietnamese while retaining the English technical vocabulary used in papers, libraries, and datasets.
- Model walkthroughs for statistical thresholds, Isolation Forest, LOF, One-Class SVM, and an introductory Autoencoder or LSTM Autoencoder module.
- Prototype builder checklist that helps the learner assemble data preparation, training, scoring, visualization, evaluation, and final explanation.

The first version should exclude:

- Real-time production monitoring.
- Integration with live SCADA, historian, or production systems.
- Enterprise authentication and role-based administration.
- Automated deployment of models into operations.
- Broad multi-domain AI learning paths unrelated to well anomaly detection.
- Full MLOps lifecycle management.
- A full browser-based notebook/runtime environment in the first version.

## Technical and Content Approach

The product should treat AI tutor capability and curriculum structure as equally important. The tutor should not merely answer generic questions; it should know the learner's module, current task, available documents, and capstone progress. Retrieval over the provided documents should support explanations, summaries, and source-aware answers.

The learning content should be staged from simple to advanced. Classical anomaly detection methods should come before deep learning because they are faster to explain, easier to debug, and often strong baselines for tabular or windowed time-series features. Deep learning should be introduced after learners understand sequence windows, reconstruction error, threshold selection, and evaluation.

The prototype workflow should encourage responsible interpretation. Anomaly detection for wells is an operational decision-support problem, not a standalone truth engine. The product should teach learners to discuss uncertainty, false alarms, missed events, data quality, and the need for expert validation.

## Vision

If successful, Learning AI Agent can become a specialized upskilling and prototyping environment for industrial AI. The initial beachhead is anomaly detection for production wells. Over time, the product can expand into related learning tracks such as predictive maintenance, production forecasting, equipment health monitoring, root-cause analysis, and MLOps for industrial time-series systems.

The long-term opportunity is to turn internal technical documents, public datasets, domain research, and AI tutoring into a repeatable applied-learning system. Instead of asking professionals to learn AI in the abstract, the product helps them learn by building useful prototypes for the assets, signals, and decisions they already understand.

## Open Questions

- What level of mathematical depth is appropriate for petroleum engineers who are new to ML?
- What source citation behavior is required from the AI tutor when answering from uploaded documents?
