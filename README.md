# Mohamed Magdy · Senior Data Analyst

**[Download CV (PDF)]([Mohamed-Magdy-CV.pdf](https://github.com/user-attachments/files/37064098/Mohamed-Magdy-CV.pdf)
)** · [LinkedIn](https://www.linkedin.com/in/mohamed-magdy-980154181) · [mohamedmagdyda@gmail.com](mailto:mohamedmagdyda@gmail.com) · [22 analytics and engineering projects](https://github.com/MohamedMagdy-MMD/MohamedMagdy-MMD/blob/main/PORTFOLIO.md)

I work with sales, finance and operations teams to define KPIs, build reporting models and reconcile the numbers executives use to make decisions.

**Professional experience** · At Mina Excellence, I build reporting for sales, profitability and collections. I also translate stakeholder requirements into data definitions and workflows across 20+ ERP and CRM modules covering eight business entities.

**Tools** · SQL Server, PostgreSQL, Power BI, DAX, Power Query and Excel

## [Consumer Complaints & Operational Risk](https://github.com/MohamedMagdy-MMD/consumer-complaints)

**Where should operations teams tackle late responses first?** Across 1.28 million complaints, debt collection accounted for 19.10% of volume and **47.35% of delays**.

[![Complaint trends, late responses and a 99% response target](https://raw.githubusercontent.com/MohamedMagdy-MMD/consumer-complaints/main/previews/overview.png)](https://github.com/MohamedMagdy-MMD/consumer-complaints)

**Recommendation** · Start with the five debt collection issues behind 10,987 late responses. Even if the entire debt collection team halved its delays, reaching 99% on-time service would still require **11,748 more timely responses** at the same volume.

[Case study](https://github.com/MohamedMagdy-MMD/consumer-complaints/blob/main/docs/CASE_STUDY.md) · [SQL checks](https://github.com/MohamedMagdy-MMD/consumer-complaints/blob/main/sql/02_validate.sql) · [DAX measures](https://github.com/MohamedMagdy-MMD/consumer-complaints/blob/main/dax/01_measures.dax)

## [Digital Payments & Fraud Detection](https://github.com/MohamedMagdy-MMD/digital-payments-fraud)

**How much fraud can a review team realistically catch?** The existing flag identified just **16 of 8,213 fraud cases** in 6.36 million simulated PaySim transactions.

[![PaySim transaction volumes, hourly activity and value by payment type](https://raw.githubusercontent.com/MohamedMagdy-MMD/digital-payments-fraud/main/previews/overview.png)](https://github.com/MohamedMagdy-MMD/digital-payments-fraud)

**Trade-off** · A broader rule caught 66.61% of cases in simulation and generated 1.19 million false alerts. I would compare rules at a fixed daily review capacity and measure fraud value detected per analyst hour.

[SQL reconciliation](https://github.com/MohamedMagdy-MMD/digital-payments-fraud/blob/main/validation/reconcile.sql) · [DAX threshold scenarios](https://github.com/MohamedMagdy-MMD/digital-payments-fraud/blob/main/validation/scenarios.dax)

## Data engineering

**[Earthquake Data Platform](https://github.com/MohamedMagdy-MMD/earthquake-data-platform) · Python, PostgreSQL, PostGIS**  
I tracked USGS revisions without double-counting earthquakes. Of 1,829,002 current events, four had conflicting timestamps. The pipeline kept them for review and excluded them from trusted reports.

[Architecture](https://github.com/MohamedMagdy-MMD/earthquake-data-platform#system-architecture) · [Automated tests](https://github.com/MohamedMagdy-MMD/earthquake-data-platform/actions/workflows/ci.yml) · [Recovery guide](https://github.com/MohamedMagdy-MMD/earthquake-data-platform/blob/main/docs/operations.md)

- [Industrial IoT Telemetry](https://github.com/MohamedMagdy-MMD/industrial-iot-telemetry) · Compare indexing and monthly partitioning on ten million simulated readings.
- [Exchange Rates Pipeline](https://github.com/MohamedMagdy-MMD/exchange-rates-pipeline) · Replay daily imports in Airflow without duplicating rates in PostgreSQL.

## More case studies

| [Credit Risk](https://github.com/MohamedMagdy-MMD/credit-risk) | [Retail Performance](https://github.com/MohamedMagdy-MMD/retail-commercial-performance) |
| :--- | :--- |
| [![Loan portfolio and charge-offs by grade](https://raw.githubusercontent.com/MohamedMagdy-MMD/credit-risk/main/previews/overview.png)](https://github.com/MohamedMagdy-MMD/credit-risk) | [![Comparable stores and commercial performance](https://raw.githubusercontent.com/MohamedMagdy-MMD/retail-commercial-performance/main/previews/overview.jpg)](https://github.com/MohamedMagdy-MMD/retail-commercial-performance) |
| **19.98%** of resolved loans charged off. I excluded active loans when comparing outcomes across grades. | Revenue grew **38.13%** while units fell **7.25%**. I checked whether growth held up across comparable stores. |
| [Lending policy simulation](https://github.com/MohamedMagdy-MMD/credit-risk/blob/main/01_SQL/MASTER_05_Policy_Simulation.sql) | [PostgreSQL growth breakdown](https://github.com/MohamedMagdy-MMD/retail-commercial-performance/blob/main/sql/analysis/04-growth-bridge.sql) |

| [E-commerce Conversion](https://github.com/MohamedMagdy-MMD/ecommerce-conversion) | [Flight Delays](https://github.com/MohamedMagdy-MMD/aviation-flight-delays) |
| :--- | :--- |
| [![Shopping sessions and conversion funnel](https://raw.githubusercontent.com/MohamedMagdy-MMD/ecommerce-conversion/main/previews/overview.png)](https://github.com/MohamedMagdy-MMD/ecommerce-conversion) | [![Airport delays and on-time performance](https://raw.githubusercontent.com/MohamedMagdy-MMD/aviation-flight-delays/main/previews/overview.png)](https://github.com/MohamedMagdy-MMD/aviation-flight-delays) |
| Only **3.43%** of eligible sessions converted. I followed shoppers from product view through checkout to find where they dropped out. | **47 of 322 airports** accounted for 80% of delay minutes. I compared airports to prioritize turnaround reviews. |
| [Star schema](https://github.com/MohamedMagdy-MMD/ecommerce-conversion/blob/main/sql/05_star_schema.sql) · [Funnel SQL](https://github.com/MohamedMagdy-MMD/ecommerce-conversion/blob/main/sql/06_funnel_analysis.sql) | [Flight performance measures](https://github.com/MohamedMagdy-MMD/aviation-flight-delays/blob/main/measures.dax) |

[Browse all 22 projects](https://github.com/MohamedMagdy-MMD/MohamedMagdy-MMD/blob/main/PORTFOLIO.md) · [Connect on LinkedIn](https://www.linkedin.com/in/mohamed-magdy-980154181) · [Email me](mailto:mohamedmagdyda@gmail.com)
