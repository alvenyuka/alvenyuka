# Alven Yuka

**Data Scientist** · Nairobi, Kenya

I use Python and SQL to answer questions about money: who is likely to repay a loan, which payments look like fraud, and how much planned aid arrives on time. My focus is credit risk, fraud and development finance.

I am also a CPA Finalist and have worked in finance at GIZ Kenya, the German development agency, since 2023, so I understand the records behind the data.

[Portfolio](https://alven-yuka.vercel.app) · [LinkedIn](https://www.linkedin.com/in/alven-yuka-610b78174/) · [alvenyuka2@gmail.com](mailto:alvenyuka2@gmail.com)

## Featured work

Each project has automated tests, and its page explains what I found, how I built it and where it falls short.

### [Credit Risk Scorecard](https://github.com/alvenyuka/Credit-Risk-Scorecard)

**Which applicants should a lender approve?** I turned 307,511 past loan applications into a points score that gives a reason for every decline. In a test on 61,503 applicants it had never seen, approving only the top 80% would have cut estimated credit losses by 47% compared with approving everyone. The cost: 17% of good borrowers turned away.

Python, logistic regression, AUC 0.754 · [Try the demo](https://credit-risk-alven.vercel.app)

### [Mobile-Money Fraud Detection](https://github.com/alvenyuka/Fraud-Detection-System)

**Can a model catch fraud without freezing honest customers?** On simulated transfers, mine caught 2,742 of 2,754 frauds with 3 false alarms. A one-line rule caught 2,688 with none, so the model's real gain is 54 more frauds, mostly large ones. I would expect lower scores on real data.

Python, XGBoost · [Try the demo](https://fraud-detection-alven.vercel.app)

### [Kenya Aid Flows](https://github.com/alvenyuka/kenya-aid-flows)

**Does aid arrive in the year it was planned for?** I cleaned 469,065 public aid transactions and compared plans with payments from 2010 to 2024. Across the 2,901 project-years I could compare, 73% of the planned money arrived in its planned year, or 61% with the UN refugee agency included.

Python, SQL, DuckDB · [See the results](https://kenya-aid-flows.vercel.app)

## More projects

- **[Kiva Microloan Funding Risk](https://github.com/alvenyuka/Kiva-Loans-Microfinance-Analytics):** finds the small loans least likely to raise their full amount. In a test on 129,017 later loans, the 10% it ranked riskiest held 76% of the missing money.
- **[NSE Liquidity Radar](https://github.com/alvenyuka/nse-liquidity-radar):** ranks Nairobi-listed shares by how likely they are to go a day without trading in the next five. It ranked them better than a simple rule in all 9 years tested, though on a short list of warnings the two were nearly equal.
- **[SACCO Stress Test](https://github.com/alvenyuka/SACCO-Stress-Test):** estimates how much a savings co-operative could lose on its loans in a downturn, using IFRS 9 rules and an invented loan book.
- **[Apple Valuation Model](https://github.com/alvenyuka/Apple-DCF-Valuation):** an Excel model built from Apple's annual reports. My main case values a share at $139.50, against a market price of $338.40 on 28 September 2026.
- **[Stock Portfolio Tracker](https://github.com/alvenyuka/Stock-Portfolio-Tracker-Analytics-Engine):** an Excel and Power BI report on a practice portfolio of 16 stocks. A Python script recalculates 55 of its figures, and all 55 match.

## Finance experience

At GIZ Kenya, where I am a Finance Specialist, I:

- cut a budget report from three days to two hours by rebuilding it in Power BI
- manage reporting for 12 donor programmes, with no audit findings in two review cycles

## Tools

- **Analysis and models:** Python (pandas, scikit-learn, XGBoost), SQL, DuckDB
- **Reporting:** Power BI, Excel, Power Query
- **Finance:** IFRS reporting, credit risk, valuation, SAP

## Contact

Have a question about lending, fraud or financial reporting that your data should answer? Email me at [alvenyuka2@gmail.com](mailto:alvenyuka2@gmail.com).
