---
layout: ../../layouts/Project.astro
title: my_health
summary: An automated pipeline that pulled Fitbit data every night into a PostgreSQL database on my home server.
type: Personal (Archived)
github: https://github.com/jaytmii/my-health-app
order: 8
---

## Problem

I wanted my own copy of my Fitbit data in a database I control, so I could query it however I liked instead of relying on the app's built-in views.

## Approach

I wrote a Python wrapper around the Fitbit Web API that handles OAuth 2.0 sign-in and loads the results into PostgreSQL. A systemd timer ran it every night, and a separate backfill script loaded historical data and filled gaps.

```mermaid
flowchart TD
    A[Nightly systemd timer] --> C[Python wrapper with OAuth 2.0]
    B[Backfill script] --> C
    C <--> D[Fitbit Web API]
    C --> E[(PostgreSQL on my home server)]
```

**Stack:** Python, pandas, SQLAlchemy, PostgreSQL 16, systemd, Ubuntu

## Data model

The data is stored in 12 fact tables across four areas:

| Area | Tables | What they cover |
|---|---|---|
| Activity | 4 | Workouts, activity types, active zones and heart rate levels |
| Health | 4 | Breathing rate, blood oxygen, VO2 max and skin temperature |
| Nutrition | 3 | Food logs, calories burned and body composition |
| Sleep | 1 | Sleep logs |

## My role

Sole developer. I built the API wrapper, database and scheduling, and I run the server it lives on.

## Outcome

The pipeline ran automatically and loaded all 12 tables. I built it knowing the Fitbit Web API would eventually be retired, which happened in fall 2026. A Flask and Plotly dashboard was designed but not built.