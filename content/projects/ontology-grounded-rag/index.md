---
title: "Ontology-Grounded RAG for SAP Digital Manufacturing"
type: "projects"
date: 2026-12-08
weight: 5
summary: "A local experiment and observability app that compares document-only answers with ontology-augmented RAG for SAP Digital Manufacturing, preserving source evidence and grading results to support investigation of answer quality and documentation improvements."
discipline: "AI Automation"
---

## Context

AI-assisted documentation answers depend on more than finding a relevant passage. Questions about SAP Digital Manufacturing often require relationships across topics: which controls apply to a process type, how services are registered, or how error-handling steps work together. Document retrieval can supply useful excerpts, but the answer may still miss a category, condition, or connection.

For UA work, I wanted a practical way to investigate whether an explicit product vocabulary and its relationships could improve those answers—and whether answer failures could help identify documentation worth reviewing. The project focuses on production process design, using a local corpus of 58 SAP Help topics and an authored ontology.

## My Role

I designed and built an ontology-grounded RAG experiment and a local web app for comparing its results. I structured the product ontology, linked its classes to source documentation, and implemented the workflow from Markdown ingestion and local embedding through answer generation, grading, and documentation proposals.

I also designed the comparison so that both arms receive the exact same retrieved passages and use the same generation model. Arm A answers from documentation alone; Arm B receives an additional relevant ontology slice. This makes the added ontology context the controlled difference in each paired attempt.

![The comparison workflow uses the same retrieved passages for document-only and ontology-grounded answers.](comparison.png)

## Key Challenges

- Product knowledge was spread across separate topics and applicability tables. The ontology needed to express useful classes and relationships while keeping its concepts traceable to documentation.
- The comparison needed to be interpretable: shared retrieval, consistent generation settings, and exact records of the context supplied to each answer, rather than two independent retrieval pipelines.
- Evaluation needed to distinguish correctness, documentation support, source matches, and wording differences. An ontology-supported claim can be useful without being supported by the retrieved documentation; a different answer is not automatically a better answer.
- Repeated questions, single-arm asks, incomplete grades, and retries had to remain separate and visible so that session totals did not hide missing evidence or count failed assessments as zero.
- Documentation proposals needed source targets and verification steps. A weak answer or retrieval score alone is insufficient evidence that the documentation is wrong.

## Deliverables

- An authored RDF/OWL ontology with product concepts, taxonomies, and declared relations, plus validation of class labels, source links, and object-property domains and ranges.
- A local ingestion pipeline that turns Markdown topics and their metadata into a linked document manifest, normalized embeddings, and a persistent Chroma vector store.
- A two-arm RAG workflow using local sentence-transformer retrieval, deterministic ontology grounding, and proxy-based generation with gpt-6.1-sol. Each answer records its passages, ontology context, citations, timing, and configuration fingerprints.
- An eight-question benchmark and evaluator using gpt-6-astra for correctness and documentation faithfulness, alongside deterministic citation and retrieval checks. Each run produces graded answers, metrics, and documentation review signals.
- A local observability GUI with Chat for the latest answers, Dashboard for attempt history and cumulative metrics, and Insights for source-linked documentation proposals. It supports Compare, A-only, and B-only asks, individual and batch grading, and retry of pending or failed assessments.
- Session archives that preserve evidence and grading transitions, plus offline regression tests and synthetic GUI acceptance tools. Each launch starts a fresh session; earlier archives remain available locally for inspection.

![The local observability app for comparing and reviewing answers.](app.png)

![The product ontology and its relationships.](ontology.png)

![The application provides evidence for reviewing documentation.](insights.png)

## Impact & Business Value

- Provides a controlled way to investigate whether structured product knowledge adds value to documentation-based answers, particularly for questions involving categories and relationships across topics.
- Makes answer behavior inspectable: reviewers can connect a grade or review signal to the exact answer, retrieved sources, and ontology context behind it.
- Converts evaluation signals into documentation proposals with source targets, suggested changes, and verification guidance, giving UA reviewers a concrete starting point for investigation.
- Supports repeatable experiments through configuration fingerprints, separate attempt records, and archived evidence, making it easier to compare changes without mixing historical runs.
- Establishes a foundation for evidence-based improvement of AI-assisted documentation. The current eight-question benchmark is exploratory; it does not establish general quality gains or prove that a flagged topic contains a defect. Human review remains part of the workflow.
