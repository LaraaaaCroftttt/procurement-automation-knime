# NovaMotion Automotive | Procurement Data Automation

An independent KNIME Analytics Platform portfolio project using synthetic automotive purchasing data. The goal is to automate the consolidation, validation and reporting of purchasing records without exposing real company data.

## Business problem

Purchasing teams receive multiple order files that may contain duplicates, missing identifiers and invalid numerical values. The workflow combines two batches, removes duplicate order IDs, labels exceptions, separates invalid records and calculates order-level spend and supplier summaries.

## Workflow design

CSV Reader (A and B) → Concatenate → Duplicate Row Filter → Rule Engine → Rule-based Row Splitter → Math Formula → CSV Writer / GroupBy → CSV Writer. The rejected branch writes a separate exception report.

## Data

Two fictional batches of 161 rows each. They contain 300 valid orders, 12 exact duplicate records and 10 intentionally invalid records.

## Validation targets

| Check | Expected |
|---|---:|
| Raw rows | 322 |
| Unique order IDs | 310 |
| Duplicate rows removed | 12 |
| Valid orders | 300 |
| Rejected records | 10 |
| Valid-order purchasing spend | EUR 1,510,225.19 |
| Valid-order quantity | 156,798 |
| Suppliers in summary | 8 |

## Reproduce

Import the exported KNIME workflow, configure input CSV paths to `data/raw/` and output CSV paths to `output/` in your local repository, then execute all nodes. Check the actual results against the validation targets. The workflow uses simulated data only.

## Workflow screenshot

![KNIME workflow](screenshots/workflow.png)

## Limitations

Validation rules are illustrative business assumptions. Duplicate rows in this dataset are exact copies; conflicting orders with the same ID would require a separate reconciliation process. This project is not connected to a live ERP or a production system.

## Exception Reporting

The workflow separates invalid purchasing records and
retains them for investigation and corrective action.

![Rejected Orders](screenshots/rejected-orders.png)

## Automated Supplier Summary

Validated purchase orders are aggregated by supplier
to generate management-ready procurement reports.

![Supplier Summary](screenshots/supplier-summary.png)
