# Alven Yuka

**Data Scientist** · Nairobi, Kenya

I use Python and SQL to answer questions about money: who is likely to repay a loan, which payments look like fraud, and how much planned aid arrives on time. My focus is credit risk, fraud and development finance.

I am also a CPA Finalist and have worked in finance at GIZ Kenya, the German development agency, since 2023, so I understand the records behind the data.

[Portfolio](https://alven-yuka.vercel.app) · [LinkedIn](https://www.linkedin.com/in/alven-yuka-610b78174/) · [alvenyuka2@gmail.com](mailto:alvenyuka2@gmail.com)

## Featured work

Each project has automated tests, and its page explains what I found, how I built it and where it falls short.

### [Credit Risk Scorecard](https://github.com/alvenyuka/Credit-Risk-Scorecard)

**Which applicants should a lender approve?** I turned 307,511 past loan applications into a points score that gives a reason for every decline. In a test on 61,503 applicants it had never seen, approving only the top 80% would have cut estimated credit losses by 47% compared with approving everyone. The cost: 17% of good borrowers turned away.

I started with the raw tables and found 55,374 people "employed" for 1,000 years, which turned out to be a code for having no job. I then added each person's loan history from six more tables, cut 62 characteristics down to 32, and wrote the model from scratch to be sure I understood it. To stay, a characteristic had to separate good payers from bad, not repeat another one, and give safer people more points. A stronger model, LightGBM, which combines many small decision trees, ranks applicants better (AUC 0.781 against 0.754, where 0.5 is a coin toss). I kept the scorecard because a declined customer is owed a reason they can follow.

Python, pandas, logistic regression · [Try the demo](https://credit-risk-alven.vercel.app)

### [Mobile-Money Fraud Detection](https://github.com/alvenyuka/Fraud-Detection-System)

**Do you need a model to catch fraud?** Not on this data. On simulated transfers my model caught 2,742 of 2,754 frauds with 3 false alarms, and two simple checks did just as well. Then I changed one habit of the thief, leaving 1% of the money behind. The checks caught nothing and the model caught 5%, so I would not trust either one before testing it on a company's own data.

The file holds 6.36 million transactions. I built the checks and the model on the earlier hours and tested them on the later ones, because a fraud team can only learn from the past. It was not a blind test, as I had seen the whole file in earlier versions. I also found a fault: the model reacts to rounding errors far smaller than a cent. With those removed, its false alarms rise from 3 to 94.

Python, XGBoost · [Try the demo](https://fraud-detection-alven.vercel.app)

### [Kenya Aid Flows](https://github.com/alvenyuka/kenya-aid-flows)

**Does aid arrive in the year it was planned for?** I cleaned 469,065 public aid transactions and compared plans with payments from 2010 to 2024. In the 2,901 cases I could compare, 73% of the planned money arrived in its year, or 61% with the UN refugee agency included. A project that got under 70% of its plan usually did so again the next year.

This is a full data pipeline. Python downloads the records, cleaning rules remove repeats and impossible dates and record how many rows each one takes out, and SQL matches each plan to its payments. Ten checks look for mistakes such as lost money or duplicate projects, and the run stops if one fails. Cleaning mattered: one organisation had repeated its budgets, adding nearly $12 billion that was never planned.

Python, SQL, DuckDB · [See the results](https://kenya-aid-flows.vercel.app)

## More projects

- **[Kiva Microloan Funding Risk](https://github.com/alvenyuka/Kiva-Loans-Microfinance-Analytics):** finds the small loans least likely to raise their full amount. In a test on 129,017 later loans, checking the riskiest 10% reached 75% of the missing money, or 84% when the score also counts the size of the loan. Sorting by size and length alone reached 73%. I left out loans from the last 60 days, because many were still raising money.
- **[NSE Liquidity Radar](https://github.com/alvenyuka/nse-liquidity-radar):** warns which Nairobi-listed shares are about to go a day without a trade. A daily list of 5 names held 57% of the cases, against 14% for names picked at random. Counting recent missed days did as well as two machine learning models. I tested each year from 2016 to 2024, training the models only on earlier years.
- **[SACCO Stress Test](https://github.com/alvenyuka/SACCO-Stress-Test):** works out how much a savings co-operative could lose on its loans in a bad year. On an invented loan book it copes with a bad year but not a very bad one, and loan dates that don't add up wipe out the bad year's cushion. I changed one assumption at a time to see which ones decide the answer.
- **[Apple Valuation Model](https://github.com/alvenyuka/Apple-DCF-Valuation):** an Excel model built from Apple's annual reports. My main case values a share at $139.50, or $146.47 to $182.23 after fixing two weaknesses I found, against a market price of $338.40 on 28 September 2026. A Python script compares 255 figures with Apple's own filings, and it caught six I had copied wrongly.
- **[Stock Portfolio Tracker](https://github.com/alvenyuka/Stock-Portfolio-Tracker-Analytics-Engine):** asks whether a practice portfolio's 32.2% yearly return was good stock picking. Two chip companies made 70% of the profit. Without them it returned 17.1%, close to the 16.7% of a US market fund. I also checked all 112 trade prices against the market, and 22 did not match.

## Finance experience

I am a Finance Specialist at GIZ Kenya, where I:

- cut a budget report from three days to two hours by rebuilding it in Power BI
- reduced unpaid balances owed to the office by 40% in five months
- manage reporting for 12 donor programmes, with no audit findings in two review cycles
- look after 10 to 15 grant agreements and local subsidies a month, from eligibility checks to final settlement
- built an Excel tool that adapts GIZ's travel claims to the rules of the Kenya and Somalia offices

## Tools

- **Analysis and models:** Python (pandas, scikit-learn, XGBoost, LightGBM)
- **Data pipelines:** SQL, DuckDB, data quality checks, automated tests with pytest and GitHub Actions
- **Reporting:** Power BI, Excel, Power Query
- **Finance:** IFRS reporting, credit risk, valuation, SAP

## Contact

Have a question about lending, fraud or financial reporting that your data should answer? Email me at [alvenyuka2@gmail.com](mailto:alvenyuka2@gmail.com).
