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

**Do you need a model to catch fraud?** Not on this data. On simulated transfers my model caught 2,742 of 2,754 frauds with 3 false alarms, and two simple checks did just as well. Then I changed one habit of the thief, leaving 1% of the money behind. The checks caught nothing and the model caught 5%, so I would not trust either one before testing it on a company's own data.

Python, XGBoost · [Try the demo](https://fraud-detection-alven.vercel.app)

### [Kenya Aid Flows](https://github.com/alvenyuka/kenya-aid-flows)

**Does aid arrive in the year it was planned for?** I cleaned 469,065 public aid transactions and compared plans with payments from 2010 to 2024. In the 2,901 cases I could compare, 73% of the planned money arrived in its year, or 61% with the UN refugee agency included. A project that got under 70% of its plan usually did so again the next year.

Python, SQL, DuckDB · [See the results](https://kenya-aid-flows.vercel.app)

## More projects

- **[Kiva Microloan Funding Risk](https://github.com/alvenyuka/Kiva-Loans-Microfinance-Analytics):** finds the small loans least likely to raise their full amount. In a test on 129,017 later loans, checking the riskiest 10% reached 75% of the missing money, or 84% when the score also counts the size of the loan. Sorting by size and length alone reached 73%.
- **[NSE Liquidity Radar](https://github.com/alvenyuka/nse-liquidity-radar):** warns which Nairobi-listed shares are about to go a day without a trade. A daily list of 5 names held 57% of the cases, against 14% for names picked at random. Counting recent missed days did as well as two machine learning models.
- **[SACCO Stress Test](https://github.com/alvenyuka/SACCO-Stress-Test):** works out how much a savings co-operative could lose on its loans in a bad year. On an invented loan book it copes with a bad year but not a very bad one, and loan dates that don't add up wipe out the bad year's cushion.
- **[Apple Valuation Model](https://github.com/alvenyuka/Apple-DCF-Valuation):** an Excel model built from Apple's annual reports. My main case values a share at $139.50, or $146.47 to $182.23 after fixing two weaknesses I found, against a market price of $338.40 on 28 September 2026.
- **[Stock Portfolio Tracker](https://github.com/alvenyuka/Stock-Portfolio-Tracker-Analytics-Engine):** asks whether a practice portfolio's 32.2% yearly return was good stock picking. Two chip companies made 70% of the profit. Without them it returned 17.1%, close to the 16.7% of a US market fund.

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
