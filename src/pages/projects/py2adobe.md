---
layout: ../../layouts/Project.astro
title: py2adobe
summary: A shared Python foundation for Adobe's data platforms, used by 20–30 people and supporting 3–4 packages.
type: Professional
order: 1
---

## Problem

Work across Adobe Analytics, Customer Journey Analytics and Experience Platform was mostly repeated by hand, and some of it wasn't being done at all.

## Approach

I started py2adobe as a side project to put all three platforms behind one Python wrapper. After it was adopted at work, I expanded it into a set of base functions, so each new package can focus on its own use case.

## What it Covers

py2adobe covers 25 modules across 3 tools and 4 areas

### Customer Journey Analytics (18 modules)

- **Reporting and export:** reports, bulk exports, projects and scheduled projects
- **Data setup:** connections, data views and configuration
- **Analysis components:** calculated metrics, filters, date ranges, annotations and audiences
- **Governance and sharing:** audit logs, alerts, assets, shares and tags
- **Data science:** support for data science workflows - basic forecasting and anomaly detection

### Adobe Experience Platform (4 modules)

- **Schema registry:** schema management
- **Data prep:** mappings that shape incoming data
- **Datastreams:** datastream configuration
- **Catalog:** catalog and dataset management

### Adobe Analytics (1 module)

- **Variables:** variable management

### User administration (1 module)

- **Users:** user management

### Shared core
- **Consumption (1 module):** cross platform consumption (rows)
- **Additional Cross Platform Functionality:** Authentication, API call retry, and common utilities live in one place, so every module handles them the same way.


## My role

Creator and original developer. I designed and built the initial library and carried out its expansion at work. Other engineers later joined and now contribute to the codebase.

## Quality

Because other packages depend on it, a break here could spread. Unit and end-to-end tests cover the library.

## Outcome

It now supports 3-4 packages and is used by 20–30 people. Manual tasks became reusable code, and some work became possible for the first time.