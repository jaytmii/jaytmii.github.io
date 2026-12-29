---
layout: ../../layouts/Project.astro
title: py2Adobe
summary: A shared Python foundation for Adobe's data platforms, used by 20–30 people and supporting 5–7 packages.
type: Professional
order: 1
---

## Problem

Work across Adobe Analytics, Customer Journey Analytics and Experience Platform was mostly repeated by hand, and some of it wasn't being done at all.

## Approach

I started py2Adobe as a side project to put all three platforms behind one Python wrapper. After it was adopted at work, I expanded it into a set of base functions, so each new package can focus on its own use case.

## My role

Creator and original developer. I designed and built the initial library and carried out its expansion at work. Other engineers later joined and now contribute to the codebase.

## Quality

Because other packages depend on it, a break here could spread. Unit and end-to-end tests cover the library.

## Outcome

It now supports 5–7 packages and is used by 20–30 people. Manual tasks became reusable code, and some work became possible for the first time.

For related public code, see [py2adobe_reporting](/projects/py2adobe-reporting/).
