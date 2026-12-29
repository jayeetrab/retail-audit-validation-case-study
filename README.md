# Retail audit and POS validation engine

Checks point-of-sale transactions and discounts against business rules, and flags the ones that break them.

> **Tata Consultancy Services (TCS) project.** I worked on this as a TCS employee for a client.
>
> **Confidentiality:** the source code, data, client name and internal details belong to TCS and its client, so they are not shared here. This page is a high-level summary of the problem, my role and the results, with a simplified diagram.

**Role:** AI/ML Engineer, Tata Consultancy Services  
**Dates:** 2024

## Results

| Measure | Result |
|---|---|
| Validation accuracy | **60% → 90%** |
| Revenue leakage prevented | **£500K+ a year** |

## The problem

Discounts applied at the till were checked by hand. That took a lot of effort and let revenue leak.

## What I built

- **Transaction checks:** a Python and LLM engine reads each transaction against the business rules.
- **Discount checks:** every discount applied at the point of sale is validated automatically.
- **Flags:** transactions that fail are flagged, replacing the manual checks.

## How it works

```mermaid
flowchart LR
  T[POS transactions<br/>and discounts] --> E[Validation engine<br/>Python and LLMs]
  B[Business rules] --> E
  E --> V[Valid]
  E --> F[Flagged]
```

## Trade-off

At 90% accuracy, some flags will still be wrong. A system like this works best at deciding where people should look first.

## Built with

Python, LLMs, validation rules

## More

[Portfolio](https://www.jayeetra-bhattacharjee.co.uk) · [LinkedIn](https://www.linkedin.com/in/jayeetrabhattacharjee) · [Other projects](https://github.com/jayeetrab)
