# Retail audit and POS validation engine

Checks point-of-sale transactions and discounts against business rules, and flags the ones that break them.

> **This is a written case study, not source code.** I built this as an employee of Tata Consultancy Services for a client, so the code, data and client name stay private. The diagram is simplified.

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
