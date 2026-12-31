---
layout: ../../layouts/Project.astro
title: AnalyticsAgent
summary: An AI agent that helps analysts and engineers find answers across telemetry specs, schemas and data pipelines
type: Professional
order: 2
---
## Problem

Answering a question about our data often meant searching several platforms by hand. This proof of concept aimed to give analysts, software engineers, analytics engineers and others one place to ask questions and get answers from all of them.

## Approach

I built the agent in Python on top of my existing packages, using a hosted model gateway as the model layer.

**Knowledge:** Telemetry specifications, standardized schemas and data pipeline documentation were embedded and stored in PostgreSQL for agentic RAG. Some data changes too often to keep re-embedding, so I built three custom MCP servers that let the agent query Adobe Experience Platform (AEP), Customer Journey Analytics (CJA) and Alation directly.

**Answer checking:** A separate evaluator agent checks every answer before the user sees it. If the RAG result isn't good enough, the agent tries the live systems through MCP. It asks the user to clarify only when both fall short.

**Access:** Users worked in a Flask back end with front end in JavaScript, HTML, and CSS that ran locally. Permissions were handled through Amazon Cognito, AWS Secrets Manager, and the Alation and Adobe API integrations.

**Observability:** Every agent step and page interaction was sent to Adobe Experience Platform's Edge Network, including questions asked, tools used and RAG success.

```mermaid
flowchart TD
    A[User logs in through Amazon Cognito] --> B[User asks a question]
    B --> C[Routing model summarizes the question and picks where to search]
    C --> D[(Search the RAG database in PostgreSQL)]
    D --> E{Evaluator agent: acceptable answer?}
    E -->|No| G[Call the relevant MCP tools: AEP, CJA or Alation]
    G --> H{Evaluator agent: acceptable answer?}
    H -->|No| I[Ask the user to clarify]
    I --> B
    E -->|Yes| F[Answer the user]
    H -->|Yes| F
    A & B & C & D & E & G & H & I & F -.-> T[Usage tracking in Adobe Experience Platform]
```

## My role

I designed and built the Agent, MCPs, and integrated it into a provided database. I also built out the schemas for tracking the data and built out testing metrics while recruiting other engineers to test.

## Quality

I tested several models against a framework of core questions to validate RAG lookup and answer correctness. Other engineers used the same method to validate the harness and models. About 9 out of 10 questions were answered correctly.

## Outcome

The proof of concept worked: it answered questions across three platforms and was tested by other engineers. It didn't move into further development.