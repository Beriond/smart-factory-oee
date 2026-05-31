# Smart Factory OEE Monitoring

## Overview

This project simulates an industrial production cell and monitors Overall Equipment Effectiveness (OEE) through a simplified data architecture.

## Business Problem

Operational efficiency indicators are often calculated manually, making it difficult to identify productivity losses and support timely decision-making.

## Business Objectives

- Simulate an industrial production line
- Consolidate operational data
- Automatically calculate OEE
- Provide operational dashboards

## Architecture

[Architecture Diagram]

## Technologies

- Python
- PostgreSQL
- SQL
- Power BI

## Repository Structure

smart-factory-oee/
│
├── README.md
│
├── docs/
│   ├── business_case.md
│   ├── architecture.md
│   ├── architecture.png
│   └── data_model.md
│
├── simulator/
│   ├── machine_a.py
│   ├── machine_b.py
│   └── generate_events.py
│
├── data/
│   ├── raw/
│   └── processed/
│
├── database/
│   ├── schema.sql
│   └── views.sql
│
├── pipelines/
│   ├── ingest.py
│   └── calculate_oee.py
│
├── dashboards/
│   └── powerbi/
│
├── notebooks/
│   └── exploratory_analysis.ipynb
│
├── requirements.txt
│
└── .gitignore

## Future Improvements

- MQTT
- Kafka
- Predictive Maintenance
