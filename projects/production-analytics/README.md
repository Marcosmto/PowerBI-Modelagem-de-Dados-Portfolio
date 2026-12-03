# Production Analytics Dashboard

## Project Overview

This project uses **Power BI** and **Excel** to explore manufacturing production records and turn operational data into information that can support production monitoring and decision-making.

The dataset contains **31,616 records** and 11 fields, covering production activity from **3 January 2021 to 9 January 2022**.

## Business Context

Production teams need visibility into output, processing time, quality results, and operational interruptions. This project organises production records around these questions:

1. How much production was approved and rejected?
2. How is production activity distributed across products and production orders?
3. How much recorded time is associated with production activities?
4. Which operational occurrences appear most frequently?
5. How can production and quality information be monitored over time?

## Dataset

The source workbook contains one worksheet, `BaseProdução`, with the following fields:

| Field | Description |
|---|---|
| Order Number (`Numero Ordem`) | Production order identifier |
| Operator (`Operador`) | Operator associated with the record |
| Product (`Produto`) | Product being processed |
| Occurrence (`Ocorrência`) | Operational occurrence or activity category |
| Start Date / Time (`Data Inicio`, `Hora Inicio`) | Start timestamp |
| End Date / Time (`Data Fim`, `Hora Fim`) | End timestamp |
| Total Hours (`Total Horas`) | Recorded duration in hours |
| Approved Quantity (`Qtd Aprovada`) | Quantity approved |
| Rejected Quantity (`Qtd Rejeitada`) | Quantity rejected |

## Dataset Snapshot

The following figures were calculated directly from the supplied Excel workbook:

| Metric | Value |
|---|---:|
| Records | 31,616 |
| Fields | 11 |
| Production orders | 8,595 |
| Distinct products | 447 |
| Distinct operators | 31 |
| Recorded hours (sum of `Total Horas`) | 39,846.55 |
| Approved quantity (sum) | 3,084,251 |
| Rejected quantity (sum) | 21,076 |
| Date coverage | 2021-01-03 to 2022-01-09 |

These are dataset-level totals, not independently audited business KPIs.

## Occurrence Categories

The source includes categories such as:

- Quality Control
- Machine Setup
- Operator Failure
- Other
- Mechanical Maintenance
- Irregular Part
- Equipment Failure
- Missing Accessory
- Electrical Maintenance

A large share of records has a blank occurrence field. Any dashboard interpretation should treat missing occurrence values as a data-quality consideration rather than assuming they represent a specific activity.

## Tools and Skills

- **Power BI:** interactive reporting and data visualisation
- **Excel:** source data inspection and preparation
- **Data Analysis:** production output, processing time, and quality metrics
- **Data Quality:** missing-category awareness and validation of source fields
- **Business Intelligence:** translating operational records into decision-support information

## Suggested Analytical Measures

The source fields support measures such as:

- Total Approved Quantity
- Total Rejected Quantity
- Total Recorded Hours
- Number of Production Orders
- Rejection Rate = Rejected Quantity / (Approved Quantity + Rejected Quantity)
- Approved Output per Recorded Hour

These are analytical opportunities based on the available fields. They should only be described as implemented dashboard measures if they are present in the Power BI model.

## Repository and Privacy

The supplied workbook contains operator names. For that reason, the raw Excel data and the Power BI file containing embedded source records are **not included in this public repository** at this stage. Before publishing those files, the data should be checked and anonymised where necessary.

## Author

**Marcos Monteiro**  
Brazil  
[GitHub](https://github.com/Marcosmto)  
[LinkedIn](https://www.linkedin.com/in/marcos-monteiro-b09270206/)

---

*Portfolio project documentation written in English for Data Analyst and Business Intelligence opportunities.*
