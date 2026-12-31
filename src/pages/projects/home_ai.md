---
layout: ../../layouts/Project.astro
title: home_ai
summary: A private AI assistant that runs on my own server, with specialist agents, web search and smart home integration.
type: Personal (Alpha)
order: 7
---

## Problem

I wanted an AI assistant that keeps my conversations on my own hardware and has no per-use fees. Running models locally gives me control over privacy, cost and how the system works.

## Approach

I built a custom Ubuntu server and used Docker and Ollama to run the best models that fit its hardware. Starting with older models to test. Around them I wrote a harness that gives the models access to web search, financial market data, restaurant preferences and personal profiles. A PostgreSQL database on the same server stores past conversations, so the assistant can use them as context.

**Hardware:** Intel Core i9-13900K, 32GB DDR5, NVIDIA RTX 3060 12GB

## How it works

A routing model reads each request and passes it to an agent that specializes in that area.

```mermaid
flowchart TD
    A[User sends a message] --> B[(Load past turns from conversations)]
    B --> C{Is the request clear?}
    C -->|No, up to 3 rounds| D[(Save pending_plan to sessions)]
    D --> Q[Ask a clarifying question]
    Q --> A
    C -->|Yes| E[Router picks a specialist agent]
    E --> F[Agent runs on a local model in Ollama]
    F <-->|if needed| G[Tools: web search, market data]
    F --> H[(Save prompt, agent and response to conversations)]
    H --> I[Reply to user]
```

Each agent uses one of three models:

| Model | Used for | Why |
|---|---|---|
| `qwen2.5:7b` | Routing, scheduling, home, security | Structured output, such as strict JSON and device commands |
| `qwen2.5:7b` | Writing | Succeeded in every story test |
| `llama3.1:8b` | Finance, news, shopping, food, general | Reasoning, summarizing and comparing options |
| `gemma3:12b` | Images | Vision |

## Screenshots

![home_ai sign-in page](/images/home_ai_login.png)

*The sign-in page.*

![home_ai start page with recent chats and ten specialist agents](/images/home_ai_landing.png)

*The start page, with chat history and the ten specialist agents.*

[![home_ai answering a question about today's weather](/images/home_ai_prompted.png)](/images/home_ai_prompted.png)

*Asking for today's weather.*

[![home_ai recommending three sandwich shops](/images/home_ai_restaurant_prompt.png)](/images/home_ai_restaurant_prompt.png)

*The router sends a restaurant question to the food agent.*

[![home_ai recommending new bathroom sinks](/images/home_ai_web_search.png)](/images/home_ai_restaurant_prompt.png)

*Asking for tips on what should go in my master bathroom.*

## Data model

I designed a three-table PostgreSQL schema to give the assistant memory between requests:

```mermaid
erDiagram
    users ||--o{ sessions : starts
    sessions ||--o{ conversations : contains
    users {
        uuid user_id PK
        text user_name UK
        timestamptz created_at
    }
    sessions {
        uuid session_id PK
        uuid user_id
        text session_name
        json pending_plan
        timestamptz created_at
    }
    conversations {
        uuid prompt_id PK
        uuid session_id FK
        text agent_type
        text user_prompt
        text agent_response
        boolean response_efficacy
        timestamptz created_at
    }
```

- **Clarifying questions carry over between requests.** `pending_plan` stores the unfinished request, so the assistant can ask a question and pick up where it left off.
- **Responses can be traced to an agent.** Each row records which agent answered, with a field for whether the response worked.

## Testing

I ran each type of task 10 times:

| Task | Successful runs |
|---|---|
| Write a short science fiction story | 10 of 10 |
| Report a specific stock's performance | 8 of 10 |
| Find a local restaurant and read its reviews | 8 of 10 |
| Search for a product | 8 of 10 |
| Analyze an uploaded picture | Not reliable yet |

## Status and next steps

home_ai works, but it's still in Alpha. Next I'm working on:

- Fixing context bugs
- Improving how conversations are recorded
- Building user profiles
- Using fewer tokens
- Adding user login (it currently runs as a single test user)
