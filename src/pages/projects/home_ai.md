---
layout: ../../layouts/Project.astro
title: home_ai
summary: A private AI assistant that runs on my own server, with specialist agents, web search and built-in answer checking.
type: Personal (Alpha)
github: https://github.com/jaytmii/home_ai
order: 7
---

## Problem

I wanted an AI assistant that keeps my conversations on my own hardware and has no per-use fees. Running models locally gives me control over privacy, cost and how the system works.

## Approach

I built a custom Ubuntu server and used Docker and Ollama to run the best models that fit its hardware. I started with older models while testing the design. Around them I wrote a harness that gives the models access to web search, web pages and stock market data. A PostgreSQL database on the same server stores past conversations, so the assistant can use them as context.

**Hardware:** Intel Core i9-13900K, 32GB DDR5, NVIDIA RTX 3060 12GB

## How it works

A routing model reads each request and passes it to an agent that specializes in that area. An evaluator then checks that the answer addresses the request before the user sees it. If the answer fails, the agent tries once more, using the evaluator's reason to improve it.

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
    H --> V{Evaluator: does it answer the request?}
    V -->|No, one retry with the reason| E
    V -->|Yes, or retry used| I[Reply to user]
```

Seven agents are built, and three more are planned:

| Model | Used for | Why |
|---|---|---|
| `qwen2.5:7b` | Routing, evaluating, scheduling | Structured output, such as strict JSON |
| `qwen2.5:7b` | Writing | Succeeded in every story test |
| `llama3.1:8b` | Finance, news, shopping, food, general | Reasoning, summarizing and comparing options |
| `gemma3:12b` | Images (planned) | Vision |
| `qwen2.5:7b` | Home and security (planned) | Structured output, such as device commands and log analysis |

## Screenshots

![home_ai sign-in page](/images/home_ai_login.png)

*The sign-in page.*

![home_ai start page with recent chats and specialist areas](/images/home_ai_landing.png)

*The start page, with chat history and specialist areas. Home, images and security are planned.*

[![home_ai answering a question about today's weather](/images/home_ai_prompted.png)](/images/home_ai_prompted.png)

*Asking for today's weather.*

[![home_ai recommending three sandwich shops](/images/home_ai_restaurant_prompt.png)](/images/home_ai_restaurant_prompt.png)

*The router sends a restaurant question to the food agent.*

[![home_ai recommending new bathroom sinks](/images/home_ai_web_search.png)](/images/home_ai_web_search.png)

*Asking for tips on what should go in my master bathroom.*

## Data model

I designed a four-table PostgreSQL schema to handle sign-in and give the assistant memory between requests:

```mermaid
erDiagram
    users ||--o{ auth_tokens : "signs in with"
    users ||--o{ sessions : starts
    sessions ||--o{ conversations : contains
    users {
        uuid user_id PK
        text user_name UK
        timestamptz created_at
    }
    auth_tokens {
        text token PK
        uuid user_id FK
        timestamptz created_at
        timestamptz expires_at
    }
    sessions {
        uuid session_id PK
        uuid user_id
        text session_name
        jsonb pending_plan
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
- **Responses can be traced to an agent.** Each row records which agent answered.
- **Every evaluation is saved.** The evaluator's pass or fail and its reason are stored, so I can see which answers failed and why.

## Testing

I tested home_ai in three layers: the models, the parts around them, and complete requests.

**Comparing models.** A script ran seven local models across nine kinds of tasks, such as scheduling, finance, writing and security, with three or four models competing on each. It recorded response time and tokens per second, and I reviewed the answers myself for quality. The built agents now use two text models, `qwen2.5:7b` and `llama3.1:8b`.

**Checking each part.** Separate scripts test the connection to Ollama, how requests are sorted by topic, the tools (web search, web pages, stock prices and time) and image analysis.

**Running complete requests.** I ran each type of task 10 times:

| Task | Successful runs |
|---|---|
| Write a short science fiction story | 10 of 10 |
| Report a specific stock's performance | 8 of 10 |
| Find a local restaurant and read its reviews | 8 of 10 |
| Search for a product | 8 of 10 |

Image analysis has only been tested on its own. It isn't reliable yet, so it isn't part of the app.

## Status and next steps

home_ai works, but it's still in Alpha. Next I'm working on:

- Fixing context bugs
- Improving how conversations are recorded
- Building the home, images and security agents
- Adding smart home integration through Home Assistant
- Building user profiles
- Using fewer tokens
- Testing user login
