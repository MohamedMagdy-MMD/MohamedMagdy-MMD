# Mohamed Magdy
### Senior Data Analyst · Business Intelligence

I help teams decide where to focus when a headline KPI hides a problem. I work with SQL Server, PostgreSQL and Power BI, from defining the grain of a dataset to testing a decision with DAX.

## Featured analysis

**[Consumer complaints and operational risk](https://github.com/mohamedmagdyda-bot/consumer-complaints)**

A **97.49%** on-time response rate still left **32,193** late replies. Debt collection represented 19.10% of complaints but 47.35% of delays.

I tested whether cutting debt collection delays in half would be enough to reach a 99% target. At the same complaint volume, that would prevent **7,622** delays and leave **11,748** more to address elsewhere. The scenario gives operations teams a reason to look beyond a single workflow.

[SQL validation](https://github.com/mohamedmagdyda-bot/consumer-complaints/blob/main/sql/02_validate.sql) · [DAX measures](https://github.com/mohamedmagdyda-bot/consumer-complaints/blob/main/dax/01_measures.dax) · [Case study](https://github.com/mohamedmagdyda-bot/consumer-complaints/blob/main/docs/CASE_STUDY.md)

## More business questions

| Project | Question and approach |
| :--- | :--- |
| [Payment fraud](https://github.com/mohamedmagdyda-bot/digital-payments-fraud) | **Can a perfectly accurate alert still fail?** Every flagged payment was fraudulent, but the control caught only **16 of 8,213** known fraud cases. I compared detection coverage with the workload for reviewers. |
| [Retail performance](https://github.com/mohamedmagdyda-bot/retail-commercial-performance) | **Did higher sales mean more units sold?** Revenue rose **38.13%** over comparable periods. I separated the contribution of unit volume from changes in revenue per unit. |
| [Credit risk](https://github.com/mohamedmagdyda-bot/credit-risk) | **Which loans belong in the denominator?** I separated **1.35M resolved loans** from the wider portfolio of 2.26M accepted loans before testing lending rules against observed outcomes. |
| [E-commerce conversion](https://github.com/mohamedmagdyda-bot/ecommerce-conversion) | **Where do shoppers leave the funnel?** I turned five months of cosmetics shopping events into a star schema to compare conversion across funnel stages and customer segments. |
| [Flight delays](https://github.com/mohamedmagdyda-bot/aviation-flight-delays) | **Which delays are worth targeting?** I compared airports against benchmarks and modelled how changes in airline, aircraft and air system delays could affect on-time performance. |


## How I work

- **Define the metric.** Agree on the population, denominator and comparison period before building the dashboard.
- **Check the numbers.** Reconcile SQL totals with DAX measures and test how filters affect the results.
- **Make the trade-off visible.** Separate historical results from scenarios and explain what the data cannot establish.

[Browse all projects](https://github.com/mohamedmagdyda-bot?tab=repositories)
