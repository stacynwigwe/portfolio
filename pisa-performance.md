---
layout: default
title: "PISA Global Performance Explorer"
kind: "Analytics project · Looker Studio"
permalink: /projects/pisa/
---

An interactive Looker Studio dashboard for comparing educational outcomes across countries, subjects and years using OECD PISA data.

[Open interactive dashboard](https://lookerstudio.google.com/reporting/1768b7a9-8875-4f71-a1b7-b01d68bcba11) · [Dashboard PDF]({{ '/pisa-performance/PISA_Global_Performance_Explorer.pdf' | relative_url }}) · [Dataset]({{ '/pisa-performance/OECD_PISA_data_clean.xlsx' | relative_url }})

## Analysis approach
I cleaned and structured the dataset in Excel around country, year, gender group, subject and score. In Looker Studio, I built five views to support comparisons:

- Global summary indicators
- Score trends over time
- Country comparisons by subject
- Gender differences by country
- Subject and year heatmap

## Observations
In my analysis, mathematics showed a wide spread between countries, science appeared relatively stable over time, and girls outperformed boys in reading in many countries. These observations depend on the selected data and filters.

## Tools
Looker Studio, Excel and GitHub.
