# Cracking the Calculation

The Foundation generates a [report alongside every new version of the repository](https://cardano-foundation.github.io/cf-java-rewards-calculation/report-latest/treasury_calculation.html).

Contributions to this repository are not limited to code alone; people can add data, links, documentation, and insights regarding the substantial differences observed in some epochs. The repository itself follows a test-driven approach, so it makes sense to begin by creating tests, such as those related to specific pool rewards in specific epochs. The Foundation has created the report for the treasury only, but we see potential to introduce this type of report for the other constituents of the ADA-Pots, as well as detailed reports about selected stake pools and member rewards in the future.

![Expanding treasury reporting: data, links, documentation and insights](Assets/part_8.1.png)

Most of the time, the treasury value averages around 3,500 ada higher than the formula predicts. The pool reap rule directs unclaimable pool deposits, such as when a pool retires and the associated stake address has already been deregistered, back to the treasury. Additionally, each pool can earn a maximum ada value for each epoch.

![Unclaimed rewards from the stake pool rewards pot return to the ada reserves](Assets/part_8.2.png)

Moving forward, the Foundation intends to utilize the reports and interactive charts coming from this repository to explain ada tokenomics to regulators, businesses, and institutions.

An open source approach always enriches the ecosystem, offering mutual benefits to all involved parties while simultaneously fostering transparency and improving the likelihood of widespread adoption of blockchain technology. The Cardano Foundation, therefore, plans to continue open sourcing repositories and solutions with a view to promoting Cardano’s open source maturity.

## Questions

1\. What does the Cardano Foundation generate alongside every new version of the repository?\
A) A new consensus protocol\
B) A closed-source database\
C) A staking pool\
**D) A report**

2\. What does the pool reap rule do with unclaimable pool deposits?\
A) Distributes them to active stake pools\
**B) Directs them back to the treasury**\
C) Converts them into transaction fees\
D) Discards them entirely
