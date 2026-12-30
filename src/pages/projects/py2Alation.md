---
layout: ../../layouts/Project.astro
title: py2Alation
summary: A Python SDK for Alation that automates updates and maintenance of analytics metadata.
type: Professional
order: 6
---

## Problem

Reading and updating Alation documentation was manual, and there was no shared foundation for building software on top of it.

## Approach

I put Alation's APIs behind one Python SDK with simple create, read, update and delete functions, so engineers and analysts comfortable with Python could automate their own workflows.

## My role

Creator and original developer. I designed and built the initial library, then expanded it to maintain metadata for variables in Adobe and Snowflake schemas.

## Quality

Unit and end-to-end tests cover the package. It maintains current variable metadata used by multiple analyst and engineering teams.

## Outcome

The SDK automated the creation of about 1,000 legacy variable descriptions and made later AI integrations possible. It's still in use, but is now on the path to deprecation.