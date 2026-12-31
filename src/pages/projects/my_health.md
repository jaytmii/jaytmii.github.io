---
layout: ../../layouts/Project.astro
title: my_health
summary: An automated pipeline that pulled Fitbit data every night into a PostgreSQL database on my home server.
type: Personal (Archived)
github: https://github.com/jaytmii/my_health_app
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

I designed a constellation schema: 13 fact tables that all share one date table, so any two measurements can be compared by day, week, month or year. The pipeline loads 12 of them; the water table was created but not used.

```mermaid
flowchart LR
    D[(dim_date)]
    subgraph Activity
        A1[fact_active_zones]
        A2[fact_activities_by_type]
        A3[fact_activity_heart_rate_levels]
        A4[fact_activity_logs]
    end
    subgraph Health
        H1[fact_breathing_rate]
        H2[fact_o2_stats]
        H3[fact_skin_temperature]
        H4[fact_vo2_logs]
    end
    subgraph Nutrition
        N1[fact_body_composition]
        N2[fact_food_logs]
        N3[fact_total_calories]
        N4[fact_water_logs]
    end
    subgraph Sleep
        S1[fact_sleep_logs]
    end
    D --- A1 & A2 & A3 & A4
    D --- H1 & H2 & H3 & H4
    D --- N1 & N2 & N3 & N4
    D --- S1
    classDef area fill:#182833,stroke:#34485a,color:#e9efed
    class Activity,Health,Nutrition,Sleep area
```

Each table's primary key matches how often its data is recorded:

| One row per | Primary key | Tables |
|---|---|---|
| Day | Date | Active zones, total calories, breathing rate, blood oxygen, skin temperature, VO2 max |
| Day and category | Date and category | Activities by type, heart rate levels |
| Logged entry | Fitbit log ID | Workouts, sleep, food, water, body composition |

<details>
<summary>Show the full table definitions (SQL)</summary>

```sql
CREATE TABLE DIM_DATE (
    DATE DATE PRIMARY KEY,
    DAY_OF_WEEK SMALLINT,
    DAY_NAME VARCHAR(10),
    WEEK_OF_YEAR SMALLINT,
    MONTH SMALLINT,
    MONTH_NAME VARCHAR(10),
    QUARTER SMALLINT,
    YEAR SMALLINT,
    IS_WEEKEND BOOLEAN
);

CREATE TABLE FACT_ACTIVE_ZONES (
    DATE DATE PRIMARY KEY,
    ACTIVE_ZONE_MINUTES INT,
    FAT_BURN_ACTIVE_ZONE_MINUTES INT,
    CARDIO_ACTIVE_ZONE_MINUTES INT,
    PEAK_ACTIVE_ZONE_MINUTES INT,
    CREATED_AT TIMESTAMP DEFAULT NOW(),
    CONSTRAINT fk_az_date FOREIGN KEY (DATE) REFERENCES DIM_DATE (DATE)
);

CREATE TABLE FACT_BODY_COMPOSITION (
    DATE DATE NOT NULL,
    LOG_ID BIGINT PRIMARY KEY,
    WEIGHT NUMERIC(10, 4),
    BMI NUMERIC(10, 4),
    BODY_FAT_PCT NUMERIC(10, 4),
    LEAN_MASS_PCT NUMERIC(10, 4),
    CONSTRAINT fk_bc_date FOREIGN KEY (DATE) REFERENCES DIM_DATE (DATE)
);

CREATE TABLE FACT_ACTIVITIES_BY_TYPE (
    DATE DATE NOT NULL,
    VALUE NUMERIC(10, 4),
    ACTIVITY VARCHAR(50) NOT NULL,
    CREATED_AT TIMESTAMP DEFAULT NOW(),
    PRIMARY KEY(DATE, ACTIVITY),
    CONSTRAINT fk_azbt_date FOREIGN KEY (DATE) REFERENCES DIM_DATE (DATE)
);

CREATE TABLE FACT_TOTAL_CALORIES (
    DATE DATE PRIMARY KEY,
    CALORIES_BURNED NUMERIC(10, 4),
    CREATED_AT TIMESTAMP DEFAULT NOW(),
    CONSTRAINT fk_tc_date FOREIGN KEY (DATE) REFERENCES DIM_DATE (DATE)
);

CREATE TABLE FACT_ACTIVITY_HEART_RATE_LEVELS (
    DATE DATE NOT NULL,
    RESTING_HEART_RATE INT,
    HEART_RATE_ZONE VARCHAR(50) NOT NULL,
    HEART_RATE_ZONE_CALORIES_OUT NUMERIC(10, 4),
    CREATED_AT TIMESTAMP DEFAULT NOW(),
    PRIMARY KEY (DATE, HEART_RATE_ZONE),
    CONSTRAINT fk_ahrl_date FOREIGN KEY (DATE) REFERENCES DIM_DATE (DATE)
);

CREATE TABLE FACT_ACTIVITY_LOGS (
    DATE DATE NOT NULL,
    LOG_ID BIGINT PRIMARY KEY,
    LOG_TYPE VARCHAR(50),
    ACTIVITY_NAME VARCHAR(50),
    CALORIES NUMERIC(10, 4),
    DISTANCE NUMERIC(10, 4),
    AVERAGE_HEART_RATE INT,
    DURATION_MS INT,
    DURATION_MINUTES NUMERIC(10, 4),
    SEDENTARY_MINUTES INT,
    LIGHT_MINUTES INT,
    FAIR_MINUTES INT,
    VERY_ACTIVE_MINUTES INT,
    CREATED_AT TIMESTAMP DEFAULT NOW(),
    CONSTRAINT fk_al_date FOREIGN KEY (DATE) REFERENCES DIM_DATE (DATE)
);

CREATE TABLE FACT_SLEEP_LOGS (
    DATE DATE NOT NULL,
    SLEEP_LOG_ID BIGINT PRIMARY KEY,
    SLEEP_DURATION_MS INT,
    SLEEP_DURATION_MINUTES NUMERIC(10, 4),
    SLEEP_DURATION_EFFICIENCY INT,
    SLEEP_START_TIME TIMESTAMP,
    SLEEP_END_TIME TIMESTAMP,
    MINUTES_TO_FALL_ASLEEP INT,
    TOTAL_MINUTES_ASLEEP INT,
    DEEP_SLEEP_MINUTES INT,
    DEEP_SLEEP_STAGE_OCCURRENCES INT,
    DEEP_SLEEP_STAGE_MINUTES_THIRTY_DAY_AVERAGE INT,
    LIGHT_SLEEP_STAGE_MINUTES INT,
    LIGHT_SLEEP_STAGE_OCCURRENCES INT,
    LIGHT_SLEEP_STAGE_MINUTES_THIRTY_DAY_AVERAGE INT,
    REM_SLEEP_STAGE_MINUTES INT,
    REM_SLEEP_STAGE_OCCURRENCES INT,
    REM_SLEEP_STAGE_MINUTES_THIRTY_DAY_AVERAGE INT,
    WAKE_SLEEP_STAGE_MINUTES INT,
    WAKE_SLEEP_STAGE_OCCURRENCES INT,
    WAKE_SLEEP_STAGE_MINUTES_THIRTY_DAY_AVERAGE INT,
    CREATED_AT TIMESTAMP DEFAULT NOW(),
    CONSTRAINT fk_sl_date FOREIGN KEY (DATE) REFERENCES DIM_DATE (DATE)
);

CREATE TABLE FACT_VO2_LOGS (
    DATE DATE PRIMARY KEY,
    VO2_MAX_LOW NUMERIC(10, 4),
    VO2_MAX_HIGH NUMERIC(10, 4),
    CREATED_AT TIMESTAMP DEFAULT NOW(),
    CONSTRAINT fk_vo2l_date FOREIGN KEY (DATE) REFERENCES DIM_DATE (DATE)
);

CREATE TABLE FACT_BREATHING_RATE (
    DATE DATE PRIMARY KEY,
    BREATHING_RATE INT,
    CREATED_AT TIMESTAMP DEFAULT NOW(),
    CONSTRAINT fk_br_date FOREIGN KEY (DATE) REFERENCES DIM_DATE (DATE)
);

CREATE TABLE FACT_SKIN_TEMPERATURE (
    DATE DATE PRIMARY KEY,
    SKIN_TEMPERATURE NUMERIC(10, 4),
    LOG_TYPE VARCHAR(50),
    CREATED_AT TIMESTAMP DEFAULT NOW(),
    CONSTRAINT fk_st_date FOREIGN KEY (DATE) REFERENCES DIM_DATE (DATE)
);

CREATE TABLE FACT_O2_STATS (
    DATE DATE PRIMARY KEY,
    MIN_O2 NUMERIC(10, 4),
    AVERAGE_O2 NUMERIC(10, 4),
    MAX_O2 NUMERIC(10, 4),
    CREATED_AT TIMESTAMP DEFAULT NOW(),
    CONSTRAINT fk_o2s_date FOREIGN KEY (DATE) REFERENCES DIM_DATE (DATE)
);

CREATE TABLE FACT_FOOD_LOGS (
    DATE DATE NOT NULL,
    LOG_ID BIGINT PRIMARY KEY,
    FOOD_NAME VARCHAR(255),
    FOOD_BRAND VARCHAR(255),
    SERVING_QUANTITY INT,
    SERVING_MEASUREMENT VARCHAR(50),
    CALORIES INT,
    CARBS_G NUMERIC(10, 4),
    FATS_G NUMERIC(10, 4),
    FIBER_G NUMERIC(10, 4),
    PROTEIN_G NUMERIC(10, 4),
    SODIUM_MG NUMERIC(10, 4),
    CREATED_AT TIMESTAMP DEFAULT NOW(),
    CONSTRAINT fk_fl_date FOREIGN KEY (DATE) REFERENCES DIM_DATE (DATE)
);

CREATE TABLE FACT_WATER_LOGS (
    DATE DATE NOT NULL,
    LOG_ID BIGINT PRIMARY KEY,
    WATER_AMOUNT_ML NUMERIC(10, 4),
    WATER_AMOUNT_OZ NUMERIC(10, 4),
    CREATED_AT TIMESTAMP DEFAULT NOW(),
    CONSTRAINT fk_wl_date FOREIGN KEY (DATE) REFERENCES DIM_DATE (DATE)
);
```

</details>

## My role

Sole developer. I built the API wrapper, database and scheduling, and I run the server it lives on.

## Outcome

The pipeline ran automatically every night. I built it knowing the Fitbit Web API would eventually be retired, which happened in fall 2026. A Flask and Plotly dashboard was designed but not built.