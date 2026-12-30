---
layout: ../../layouts/Project.astro
title: py2adobe_reporting
summary: An open-source Python package for pulling reports from Adobe Customer Journey Analytics and data from Experience Platform.
type: Professional
github: https://github.com/jaytmii/py2adobe_reporting_package
pypi: https://pypi.org/project/py2adobe-reporting/
order: 2
---

## What it does

- Pulls time series, multi-metric and breakdown reports from Customer Journey Analytics, limited only by the rows available in your workspace
- Runs SQL against Experience Platform's Data Distiller and returns pandas DataFrames
- Handles server-to-server authentication,  pagination, and retry functionality
- Optional Plotly charts for each main reporting function

## Install

```bash
pip install py2adobe_reporting
```
