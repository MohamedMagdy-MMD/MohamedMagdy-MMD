# Mohamed Magdy · Senior Data Analyst & Data Engineer

**[Download CV (PDF)](https://raw.githubusercontent.com/MohamedMagdy-MMD/MohamedMagdy-MMD/main/Mohamed-Magdy-CV.pdf)** · [LinkedIn](https://www.linkedin.com/in/mohamed-magdy-980154181) · [mohamedmagdyda@gmail.com](mailto:mohamedmagdyda@gmail.com) · [23 projects](https://github.com/MohamedMagdy-MMD/MohamedMagdy-MMD/blob/main/PORTFOLIO.md)

I build data pipelines and Power BI reports that connect operational events to business decisions. In [E-Commerce CDC](https://github.com/MohamedMagdy-MMD/ecommerce-cdc-platform), I reconciled orders and payments across two databases. In [Consumer Complaints](https://github.com/MohamedMagdy-MMD/consumer-complaints), I traced 47.35% of late responses to one product.

**At Mina Excellence**, I build sales, profitability and collections reports. I translate business requirements into data definitions and workflows across 20+ ERP and CRM modules covering eight business entities.

**Analytics** · Power BI, DAX, Power Query, SQL Server, Excel<br>
**Engineering** · Python, SQL Server CDC, Debezium, Kafka, PostgreSQL, PostGIS, dbt, Airflow, Docker

[E-Commerce CDC](https://github.com/MohamedMagdy-MMD/ecommerce-cdc-platform) · [Operational risk](#risk) · [Streaming and pipelines](#data-engineering) · [Fraud detection](#fraud) · [More dashboards](#more-case-studies)

## [E-Commerce CDC Platform](https://github.com/MohamedMagdy-MMD/ecommerce-cdc-platform)

**SQL Server CDC · Debezium · Kafka · Python · PostgreSQL · dbt · Airflow**

**Can finance trust the balance after a consumer crashes?** I tested failures before and after the PostgreSQL commit. Both inserts recovered with **zero missing events or duplicate writes**. Across **5 million synthetic records**, all **360 source-to-warehouse hash groups** matched.

| System architecture | Real-time CDC |
| :---: | :---: |
| [![E-commerce CDC architecture from SQL Server to PostgreSQL](https://raw.githubusercontent.com/MohamedMagdy-MMD/ecommerce-cdc-platform/main/images/system-architecture.png)](https://github.com/MohamedMagdy-MMD/ecommerce-cdc-platform) | [![An order change moves through Kafka to a durable checkpoint](https://raw.githubusercontent.com/MohamedMagdy-MMD/ecommerce-cdc-platform/main/images/real-time-cdc.gif)](https://github.com/MohamedMagdy-MMD/ecommerce-cdc-platform) |
| **Crash recovery and replay** | **Financial reconciliation** |
| [![Rollback and replay versus offset repair](https://raw.githubusercontent.com/MohamedMagdy-MMD/ecommerce-cdc-platform/main/images/crash-recovery-replay.gif)](https://github.com/MohamedMagdy-MMD/ecommerce-cdc-platform) | [![Order value, payments, outstanding balance and validation results](https://raw.githubusercontent.com/MohamedMagdy-MMD/ecommerce-cdc-platform/main/images/final-results-validation.png)](https://github.com/MohamedMagdy-MMD/ecommerce-cdc-platform) |

[Pipeline code](https://github.com/MohamedMagdy-MMD/ecommerce-cdc-platform/blob/main/consumer/streaming.py) · [Recovery tests](https://github.com/MohamedMagdy-MMD/ecommerce-cdc-platform/blob/main/docs/recovery/README.md) · [Validation report](https://github.com/MohamedMagdy-MMD/ecommerce-cdc-platform/blob/main/benchmarks/README.md) · [GitHub Actions](https://github.com/MohamedMagdy-MMD/ecommerce-cdc-platform/actions/workflows/ci.yml)

<a name="risk"></a>

## [Consumer Complaints & Operational Risk](https://github.com/MohamedMagdy-MMD/consumer-complaints)

**Where should operations teams tackle late responses first?** Across 1.28 million complaints, debt collection accounted for 19.10% of volume and **47.35% of delays**.

[![Complaint trends, late responses and a 99% response target](https://raw.githubusercontent.com/MohamedMagdy-MMD/consumer-complaints/main/previews/overview.png)](https://github.com/MohamedMagdy-MMD/consumer-complaints)

**Recommendation** · Start with the five debt collection issues behind 10,987 late responses. Even if the entire debt collection team halved its delays, reaching 99% on-time service would still require **11,748 more timely responses** at the same volume.

[Case study](https://github.com/MohamedMagdy-MMD/consumer-complaints/blob/main/docs/CASE_STUDY.md) · [SQL checks](https://github.com/MohamedMagdy-MMD/consumer-complaints/blob/main/sql/02_validate.sql) · [DAX measures](https://github.com/MohamedMagdy-MMD/consumer-complaints/blob/main/dax/01_measures.dax)

## Data engineering

### [Real-Time Seat Booking](https://github.com/MohamedMagdy-MMD/real-time-seat-booking)

**Kafka · Python · PostgreSQL**

**Can a consumer restart without booking a seat twice?** I forced a crash between the database and Kafka commits. Replaying **250 records** caused no extra booking changes. In a separate **5 million** message test, all three partitions finished with zero lag.

| System architecture | Crash recovery |
| :---: | :---: |
| [![Real-Time Seat Booking — System architecture](https://raw.githubusercontent.com/MohamedMagdy-MMD/real-time-seat-booking/main/images/architecture.png)](https://github.com/MohamedMagdy-MMD/real-time-seat-booking) | [![Real-Time Seat Booking — Crash recovery](https://raw.githubusercontent.com/MohamedMagdy-MMD/real-time-seat-booking/main/images/recovery.gif)](https://github.com/MohamedMagdy-MMD/real-time-seat-booking) |

### [Earthquake Data Platform](https://github.com/MohamedMagdy-MMD/earthquake-data-platform)

**Python · PostgreSQL · PostGIS**

**Which earthquake reports can analysts trust?** I kept revisions separate from the current catalog. Of **1,829,002 events**, four had conflicting timestamps. I kept those records for review and excluded them from trusted reports.

| System architecture | USGS ingestion |
| :---: | :---: |
| [![Earthquake Data Platform — System architecture](https://raw.githubusercontent.com/MohamedMagdy-MMD/earthquake-data-platform/main/images/Earthquake-Architecture.png)](https://github.com/MohamedMagdy-MMD/earthquake-data-platform) | [![Earthquake Data Platform — USGS ingestion](https://raw.githubusercontent.com/MohamedMagdy-MMD/earthquake-data-platform/main/images/Earthquake-Data-Pipeline.gif)](https://github.com/MohamedMagdy-MMD/earthquake-data-platform) |

### [Industrial IoT Telemetry](https://github.com/MohamedMagdy-MMD/industrial-iot-telemetry)

**PostgreSQL · SQL · Docker**

**When does partitioning help?** I compared seven queries across four layouts on **10 million simulated readings**. An index cut a June sensor lookup from 742.731 ms to 1.287 ms. Monthly partitions helped on a different query, cutting full sensor history time by **78.1%** versus the indexed table.

| System architecture | Partition pruning |
| :---: | :---: |
| [![Industrial IoT Telemetry — System architecture](https://raw.githubusercontent.com/MohamedMagdy-MMD/industrial-iot-telemetry/main/images/Industrial-IoT-Storage-Architecture.png)](https://github.com/MohamedMagdy-MMD/industrial-iot-telemetry) | [![Industrial IoT Telemetry — Partition pruning](https://raw.githubusercontent.com/MohamedMagdy-MMD/industrial-iot-telemetry/main/images/Industrial-IoT-Partitioning-Pruning.gif)](https://github.com/MohamedMagdy-MMD/industrial-iot-telemetry) |

### [Exchange Rates Pipeline](https://github.com/MohamedMagdy-MMD/exchange-rates-pipeline)

**Airflow · Python · PostgreSQL**

**Can a daily import safely run again?** I tested a rolling seven-day window. Three runs processed **63 observations** and left **21 unique rates**. A separate SQL check confirmed that a correction updates the existing rate.

| System architecture | Daily refresh |
| :---: | :---: |
| [![Exchange Rates Pipeline — System architecture](https://raw.githubusercontent.com/MohamedMagdy-MMD/exchange-rates-pipeline/main/images/Exchange-Rates-System-Architecture.png)](https://github.com/MohamedMagdy-MMD/exchange-rates-pipeline) | [![Exchange Rates Pipeline — Daily refresh](https://raw.githubusercontent.com/MohamedMagdy-MMD/exchange-rates-pipeline/main/images/Exchange-Rates-Automated-Data-Pipeline.gif)](https://github.com/MohamedMagdy-MMD/exchange-rates-pipeline) |

<a name="fraud"></a>

## [Digital Payments & Fraud Detection](https://github.com/MohamedMagdy-MMD/digital-payments-fraud)

**How much fraud can a review team realistically catch?** The existing flag identified just **16 of 8,213 fraud cases** in 6.36 million simulated PaySim transactions.

[![PaySim transaction volumes, hourly activity and value by payment type](https://raw.githubusercontent.com/MohamedMagdy-MMD/digital-payments-fraud/main/previews/overview.png)](https://github.com/MohamedMagdy-MMD/digital-payments-fraud)

**Trade-off** · A broader rule caught 66.61% of cases in simulation and generated 1.19 million false alerts. I would compare rules at a fixed daily review capacity and measure fraud value detected per analyst hour.

[SQL reconciliation](https://github.com/MohamedMagdy-MMD/digital-payments-fraud/blob/main/validation/reconcile.sql) · [DAX threshold scenarios](https://github.com/MohamedMagdy-MMD/digital-payments-fraud/blob/main/validation/scenarios.dax)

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

[Browse all 24 projects](https://github.com/MohamedMagdy-MMD/MohamedMagdy-MMD/blob/main/PORTFOLIO.md) · [Connect on LinkedIn](https://www.linkedin.com/in/mohamed-magdy-980154181) · [Email me](mailto:mohamedmagdyda@gmail.com)
