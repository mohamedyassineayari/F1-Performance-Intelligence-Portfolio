# F1 Teammate Performance Intelligence

**Author:** Mohamed Yacine Ayari

Personal Business Intelligence and Data Analytics project focused on the 2025 Formula 1 season.

## About the project

I chose Formula 1 because I wanted to work on a subject I enjoy while practicing the full BI workflow, from collecting data through an API to building an interactive Power BI report.

The goal was to compare teammates beyond championship points by looking at qualifying performance, race pace, tyre strategy, pit stops and consistency throughout the season.

## Project workflow

API extraction → Data cleaning and transformation → PostgreSQL data warehouse → Power BI report → Data validation

| Tool | How I used it |
| --- | --- |
| Python, Requests | API extraction and ETL |
| Pandas, NumPy, PyArrow | Data cleaning and calculations |
| PostgreSQL, SQL | Dimensional data warehouse |
| Power BI, Power Query, DAX | Interactive reporting and performance indicators |
| unittest | Automated data validation |

## Project Architecture

![Project architecture](docs/architecture.png)

## Data Warehouse

![Warehouse schema](docs/warehouse_schema.png)

## Project in numbers

| Indicator | Count |
| --- | ---: |
| Grands Prix covered | 24 |
| Drivers | 21 |
| Constructors | 10 |
| Competitive sessions | 60 |
| Teammate comparisons | 599 |
| Lap records processed | 36,926 |
| Dimension tables | 7 |
| Fact tables | 6 |
| Automated validation tests passed | 8/8 |

These figures describe the data snapshot used in my project.

## Power BI report

The report contains three pages.

### 1. Teammate Head-to-Head

For these screenshots, I selected Lando Norris and Oscar Piastri at the British Grand Prix. The page compares results, qualifying performance, race pace, tyre strategy, pit stops and season performance.

![Teammate overview](docs/screenshots/Teammate%20Overview.png)

![Race and qualifying](docs/screenshots/Race%20And%20Qualifying.png)

![Season performance](docs/screenshots/Season%20Performance.png)

![Head-to-head and reliability](docs/screenshots/H2H%20And%20Reliability.png)

### 2. Season Overview

This page shows the driver and constructor standings, season statistics and championship points progression.

![Season overview](docs/screenshots/Season%20Overview.png)

### 3. Data Quality & Methodology

This page shows data coverage by Grand Prix, the main calculation rules and the limitations of the analysis.

![Data quality and methodology](docs/screenshots/Data%20Quality.png)

## What I learned

One of the most useful parts of the project was checking how data cleaning decisions affected the final dashboard. I worked on missing API records, race interruption detection, tyre and weather matching, and inconsistencies between championship snapshots and session results.

I also checked the championship totals against the published standings and used automated tests to validate the processed data before building the final report.

## AI assistance

I used ChatGPT to help plan the project, develop and troubleshoot parts of the Python, SQL and DAX code, prepare tests and documentation, and produce a warehouse schema illustration. I implemented and ran the project locally, built the Power BI report and reviewed the results.

## Source code and access

This repository is a public-facing portfolio showcase. The complete implementation, detailed documentation and project files are kept private. Access may be granted upon request for recruitment, academic or professional review through my GitHub profile.

## Sources

- [OpenF1](https://openf1.org/) — API and data documentation.
- [Formula 1](https://www.formula1.com/) — published championship results used for validation.

This is an independent educational project and is not affiliated with Formula 1 or its teams. Third-party data and assets remain subject to their respective terms.
