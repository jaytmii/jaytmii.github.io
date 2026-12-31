---
layout: ../../layouts/Project.astro
title: py2Adobe_telemetry_transformer
summary: A schema management and data prep tool that maps company telemetry to Adobe's XDM format, used to migrate over a thousand analytics variables.
type: Professional
order: 4
---

## Problem

Moving from legacy Adobe Analytics to Customer Journey Analytics meant reassessing every analytics asset and rethinking how they were built. Over a thousand variables had to be created.

## Approach

I built on py2adobe, adding functions that recursively walk any schema and generate the data prep mappings needed to standardize its telemetry. The package also includes a testing framework that confirms each variable produces the expected output.

## My role

Creator and original developer. I built py2adobe, then used it to solve this migration and provide infrastructure that could scale across multiple platforms.

## Quality

Analysts depend on these measurements being correct, so every variable has unit tests and automated end-to-end tests on live data. The unit tests run an expected payload through the mapping logic and check that:

- The input properties exist in the schema
- The XDM logic is within the character limit
- The mapping output is the expected output based off the expected input

## Outcome

The move from client-side to server-side dispatch is complete, with greater than a thousand variables migrated and tested. A team of engineers now maintains it.