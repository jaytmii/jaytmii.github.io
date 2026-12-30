---
layout: ../../layouts/Project.astro
title: AnalyticsAgent
summary: An AI agent that helps analysts and engineers find answers across telemetry specs, schemas and data pipelines
type: Professional
order: 1
---
## Problem

No access to AI based tooling existed at the time of this POC for the specific areas needed, this aimed to provide analysts, software engineers, analytics engineers, and others data and tool use across platforms

## Approach

## Approach

I built the agent in Python on top of my existing packages, using the company's internal generative AI gateway as the model layer.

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

Testing was handled via simple testing framework for core questions to different models that were selected as well as validation of succesful RAG lookup and question answer. Additional engineers also employed this methodology to validate harness and model success for the subject matter, resulting in a high success rate for every 9 out of 10 questions returning correctly.

## Outcome

The proof of concept worked: it answered questions across three platforms and was tested by other engineers. It didn't move into further development.