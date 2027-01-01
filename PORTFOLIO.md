# Analytics and data engineering portfolio · Mohamed Magdy

[Profile](https://github.com/MohamedMagdy-MMD) · [LinkedIn](https://www.linkedin.com/in/mohamed-magdy-980154181) · [Email](mailto:mohamedmagdyda@gmail.com)

Each of the 19 analytics projects opens with a Power BI dashboard, findings and a recommended decision. The case studies use historical or simulated data. Scenario estimates describe possible outcomes.


## Data engineering

- **[E-Commerce CDC Platform](https://github.com/MohamedMagdy-MMD/ecommerce-cdc-platform)** · SQL Server CDC · Debezium · Kafka · PostgreSQL · dbt · Airflow
  I reconciled 5 million synthetic rows across 360 matching hash groups and verified recovery before and after the database commit. [Architecture and results](https://github.com/MohamedMagdy-MMD/ecommerce-cdc-platform#system-architecture)

- **[Real-Time Seat Booking](https://github.com/MohamedMagdy-MMD/real-time-seat-booking)** · Kafka · Python · PostgreSQL
  I forced a crash between the database and Kafka commits. Replaying **250 records** caused no extra booking changes. In a separate **5 million** message test, all three partitions finished with zero lag.

- **[Earthquake Data Platform](https://github.com/MohamedMagdy-MMD/earthquake-data-platform)** · Python · PostgreSQL · PostGIS
  I kept revisions separate from the current catalog. Of **1,829,002 events**, four had conflicting timestamps. I kept those records for review and excluded them from trusted reports.

- **[Industrial IoT Telemetry](https://github.com/MohamedMagdy-MMD/industrial-iot-telemetry)** · PostgreSQL · SQL · Docker
  I compared seven queries across four layouts on **10 million simulated readings**. An index cut a June sensor lookup from 742.731 ms to 1.287 ms. Monthly partitions helped most on a different query, cutting full sensor history time by **78.1%** versus the indexed table.

- **[Exchange Rates Pipeline](https://github.com/MohamedMagdy-MMD/exchange-rates-pipeline)** · Airflow · Python · PostgreSQL
  I tested a rolling seven-day window. Three runs processed **63 observations** and left **21 unique rates**. A separate SQL check confirmed that a correction updates the existing rate.

## Risk and financial decisions

- **[Consumer complaints](https://github.com/MohamedMagdy-MMD/consumer-complaints)** · Which response queues should managers address first?
- **[Payment fraud](https://github.com/MohamedMagdy-MMD/digital-payments-fraud)** · How much review work comes with higher fraud detection?
- **[Credit risk](https://github.com/MohamedMagdy-MMD/credit-risk)** · How would tighter lending rules change retained volume and charge-offs?
- **[Banking](https://github.com/MohamedMagdy-MMD/banking-financial-risk)** · Which grades account for the largest principal shortfall after charge-offs?
- **[Insurance](https://github.com/MohamedMagdy-MMD/insurance-claims)** · Which aging claims carry the greatest financial exposure?

## Sales and customer behavior

- **[Retail growth](https://github.com/MohamedMagdy-MMD/retail-commercial-performance)** · Why did revenue rise while unit sales fell?
- **[Conversion](https://github.com/MohamedMagdy-MMD/ecommerce-conversion)** · Where do shoppers leave the purchase funnel?
- **[Online sales](https://github.com/MohamedMagdy-MMD/ecommerce-sales)** · How much revenue remains after credits and reversals?
- **[Fashion retail](https://github.com/MohamedMagdy-MMD/fashion-retail)** · How should seasonal buying plans differ across markets?
- **[Hospitality](https://github.com/MohamedMagdy-MMD/european-hotel-reviews)** · Which service issues dominate the lowest ratings?

## Operations and transport

- **[Aviation](https://github.com/MohamedMagdy-MMD/aviation-flight-delays)** · Which airports account for the most delay minutes?
- **[Supply chain](https://github.com/MohamedMagdy-MMD/global-supply-chain)** · Which orders need attention after excluding cancellations?
- **[Taxi demand](https://github.com/MohamedMagdy-MMD/nyc-taxi)** · When would additional vehicles be most useful?
- **[Road safety](https://github.com/MohamedMagdy-MMD/nyc-road-safety)** · Where do frequent crashes coincide with severe outcomes?
- **[Hospital operations](https://github.com/MohamedMagdy-MMD/healthcare-operations)** · How does prior inpatient use relate to 30-day returns?

## Energy, quality and monitoring

- **[Power grid](https://github.com/MohamedMagdy-MMD/energy-grid-analysis)** · How often would a peak demand cap require intervention?
- **[Home energy](https://github.com/MohamedMagdy-MMD/household-energy-efficiency)** · Which unusual usage episodes merit investigation?
- **[Food labels](https://github.com/MohamedMagdy-MMD/food-quality)** · Which product records need a labelling review?
- **[Network monitoring](https://github.com/MohamedMagdy-MMD/network-traffic-analysis)** · How much do duplicate flows inflate alert recall?
