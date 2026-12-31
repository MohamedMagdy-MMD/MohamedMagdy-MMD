# Mohamed Magdy · Senior Data Analyst

**Power BI · SQL Server · PostgreSQL · DAX**  /  [All projects](https://github.com/mohamedmagdyda-bot?tab=repositories)

I build dashboards that help operations and risk teams decide where to intervene and how to measure the result.

## [Consumer Complaints & Operational Risk](https://github.com/mohamedmagdyda-bot/consumer-complaints)

Debt collection accounted for **19.10% of complaints** and **47.35% of late responses**.

[![Complaint trends, late responses and a 99% response target](https://raw.githubusercontent.com/mohamedmagdyda-bot/consumer-complaints/main/previews/overview.png)](https://github.com/mohamedmagdyda-bot/consumer-complaints)

**Would halving debt collection delays reach the 99% target?** At the same volume, that change would prevent 7,622 delays and leave 11,748 more to address across other workflows.

[Case study](https://github.com/mohamedmagdyda-bot/consumer-complaints/blob/main/docs/CASE_STUDY.md) · [SQL validation](https://github.com/mohamedmagdyda-bot/consumer-complaints/blob/main/sql/02_validate.sql) · [DAX measures](https://github.com/mohamedmagdyda-bot/consumer-complaints/blob/main/dax/01_measures.dax)

## [Digital Payments & Fraud Detection](https://github.com/mohamedmagdyda-bot/digital-payments-fraud)

The existing flag caught **16 of 8,213 fraud cases** in 6.36 million simulated PaySim transactions.

[![PaySim transaction volumes, hourly activity and value by payment type](https://raw.githubusercontent.com/mohamedmagdyda-bot/digital-payments-fraud/main/previews/overview.png)](https://github.com/mohamedmagdyda-bot/digital-payments-fraud)

A broader rule lifted recall to **66.61%** in simulation but generated **1.19 million false positives**. I compared detection gains with the number of alerts an investigation team would have to review.

## Selected dashboards

| [Retail Performance](https://github.com/mohamedmagdyda-bot/retail-commercial-performance) | [Credit Risk](https://github.com/mohamedmagdyda-bot/credit-risk) |
| :--- | :--- |
| [![Comparable stores and commercial performance](https://raw.githubusercontent.com/mohamedmagdyda-bot/retail-commercial-performance/main/previews/overview.jpg)](https://github.com/mohamedmagdyda-bot/retail-commercial-performance) | [![Loan portfolio and charge-offs by grade](https://raw.githubusercontent.com/mohamedmagdyda-bot/credit-risk/main/previews/overview.png)](https://github.com/mohamedmagdyda-bot/credit-risk) |
| Revenue grew **38.13%** while units fell **7.25%**. I separated same-store growth from changes in sales per unit. | **19.98%** of resolved loans charged off. I tested lending rules on loans with known outcomes. |

| [E-commerce Conversion](https://github.com/mohamedmagdyda-bot/ecommerce-conversion) | [Flight Delays](https://github.com/mohamedmagdyda-bot/aviation-flight-delays) |
| :--- | :--- |
| [![Shopping sessions and conversion funnel](https://raw.githubusercontent.com/mohamedmagdyda-bot/ecommerce-conversion/main/previews/overview.png)](https://github.com/mohamedmagdyda-bot/ecommerce-conversion) | [![Airport delays and on-time performance](https://raw.githubusercontent.com/mohamedmagdyda-bot/aviation-flight-delays/main/previews/overview.png)](https://github.com/mohamedmagdyda-bot/aviation-flight-delays) |
| **3.43%** of eligible sessions converted. I traced the largest drop before checkout to the step between product view and cart. | **47 of 322 airports** accounted for 80% of delay minutes. I identified where turnaround improvements could have the greatest reach. |

## How I validate the analysis

I define the population and comparison period, reconcile SQL totals with DAX measures, and check how filters change each denominator. I label simulations separately so readers can distinguish observed results from potential outcomes.

[Explore all 19 analytics projects →](https://github.com/mohamedmagdyda-bot?tab=repositories)
