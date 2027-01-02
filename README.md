# Alven Yuka

**Data Scientist** · Nairobi, Kenya

I use Python and SQL to answer questions about money: who is likely to repay a loan, which payments look like fraud, and how much planned aid arrives on time. My focus is credit risk, fraud and development finance.

I am also a CPA Finalist and have worked in finance at GIZ Kenya, the German development agency, since 2023, so I understand the records behind the data.

[Portfolio](https://alven-yuka.vercel.app) · [LinkedIn](https://www.linkedin.com/in/alven-yuka-610b78174/) · [alvenyuka2@gmail.com](mailto:alvenyuka2@gmail.com)

## Featured work

Four projects, each shown the way I worked through it: the question, the answer, then the steps from raw data to the final test.

### 1. [Kiva Microloan Funding Risk](https://github.com/alvenyuka/Kiva-Loans-Microfinance-Analytics)

**Which small loans will not raise their full amount?**

![Line chart: checking 10% of loans reaches 75% of the missing money with the model, 84% when its score is multiplied by the loan amount, and 73% with a simple sort](https://raw.githubusercontent.com/alvenyuka/Kiva-Loans-Microfinance-Analytics/main/figs/shortfall_capture.png)

**Answer:** in a test on 129,017 later loans, checking the riskiest 10% reached 75% of the missing money, or 84% when the score also counts the size of the loan. Sorting by size and length alone reached 73%.

- **Explored:** only 16% of loans posted in the data's last week looked funded, against 94% of the oldest. Many of the new ones were still raising money.
- **Cleaned:** I left out the 26,122 newest loans, because their result was not known yet.
- **Modelled:** I compared two simple orderings with four models, using only facts known on the day a loan is posted. LightGBM, which adds up many small decision trees, ranked the loans best.
- **Tested:** on the latest 20% of loans, then again on 200 redrawn sets of test weeks. The size-weighted list's lead over simple sorting held up. The plain model's small lead did not. I added the weighted list after seeing test results, so it still needs a check on newer loans.
- **Weak spot:** the plain model's top 10% finds 73% of men's loans that fell short, but only 53% of women's. I did not check the weighted list this way.

Python, pandas, LightGBM, SHAP · [Read the notebook](https://github.com/alvenyuka/Kiva-Loans-Microfinance-Analytics/blob/main/Kiva_Loans_Microfinance_Analytics.ipynb)

### 2. [Credit Risk Scorecard](https://github.com/alvenyuka/Credit-Risk-Scorecard)

**Which applicants should a lender approve?**

![Bar chart of default rate by score group: highest for the lowest scores and falling steadily as the score rises](https://raw.githubusercontent.com/alvenyuka/Credit-Risk-Scorecard/main/figures/default_rate_by_band.png)

**Answer:** approving only the top 80% would have cut estimated credit losses by 47% compared with approving everyone. The cost is 17% of good borrowers turned away.

- **Explored:** 307,511 past applications. 55,374 people had been "employed" for 1,000 years, which turned out to be a code for having no job.
- **Cleaned:** I marked that code as missing and rolled six more tables of loan history up to one row per person.
- **Modelled:** I cut 62 characteristics down to 32, then wrote a logistic regression from scratch and turned it into points, so every decline comes with a reason.
- **Tested:** on 61,503 applicants it had not learned from. Of the lowest-scoring tenth, 26.4% defaulted. Of the highest, 1.3% did.
- **Weak spot:** LightGBM ranks applicants better (AUC 0.781 against 0.754, where 0.5 is a coin toss). I kept the scorecard because a declined customer is owed a reason they can follow.

Python, pandas, logistic regression · [Score an applicant](https://credit-risk-alven.vercel.app) · [Read the notebook](https://github.com/alvenyuka/Credit-Risk-Scorecard/blob/main/Credit_Risk_Scorecard.ipynb)

### 3. [Mobile-Money Fraud Detection](https://github.com/alvenyuka/Fraud-Detection-System)

**Do you need a model to catch fraud?**

![Bar chart. When the thief takes everything, all three methods catch 99.9%. When the thief leaves 1% behind, the two checks catch none, the model 5% and the wider check 99.9%. When the thief leaves 10% behind, the model catches 5% and both kinds of check none](https://raw.githubusercontent.com/alvenyuka/Fraud-Detection-System/main/figures/thief_leaves_some.png)

**Answer:** not on this data. On simulated transfers my model caught 2,742 of 2,754 frauds with 3 false alarms, and two simple checks did just as well.

- **Explored:** 6.36 million transactions. Nothing was missing, but nine in ten honest transfers and cash-outs sent more money than the sender had.
- **Cleaned:** I kept the two transaction types where fraud happens, and marked the strange balances instead of dropping them.
- **Modelled:** XGBoost, which also combines many small decision trees, learned from the earlier hours. I found the two simple checks in those same hours.
- **Tested:** on the later hours, then with one habit of the thief changed. When 1% of the money is left behind, the checks catch nothing and the model catches 5%.
- **Weak spot:** the model reacts to rounding errors far smaller than a cent. With those removed, its false alarms rise from 3 to 94. I would not trust the model or the checks before testing them on a company's own data.

Python, XGBoost · [Try the demo](https://fraud-detection-alven.vercel.app) · [Read the notebook](https://github.com/alvenyuka/Fraud-Detection-System/blob/main/Fraud_Detection_System.ipynb)

### 4. [Kenya Aid Flows](https://github.com/alvenyuka/kenya-aid-flows)

**Does aid arrive in the year it was planned for?**

![Bar chart of aid planned for Kenya each year from 2010 to 2024, and how much of it arrived in its year, for the 2,901 cases I could compare](https://raw.githubusercontent.com/alvenyuka/kenya-aid-flows/main/figures/planned_vs_disbursed_by_year.png)

**Answer:** 73% of the planned money did, across the 2,901 cases I could compare from 2010 to 2024. I say a project fell short when it got under 70% of its plan. Where I could follow a project into the next year, 64% fell short again after a short year, against 13% after a year that went fine.

- **Collected:** Python downloads the public records, 469,065 transactions and 113,136 budget lines.
- **Explored:** payments were nearly five times the plan in one year and a fifth of it in another. One organisation had repeated its budgets, adding nearly $12 billion that was never planned.
- **Cleaned:** rules remove repeats and impossible dates, and record how many rows each one takes out.
- **Compared:** SQL matches each project's plan to its payments. Ten checks look for mistakes, and the pipeline stops if one fails.
- **Weak spot:** most cases did not have enough information to compare, and three organisations are left out. With the UN refugee agency back in, 73% falls to 61%.

Python, SQL, DuckDB, GitHub Actions · [See the results](https://kenya-aid-flows.vercel.app) · [Read the notebook](https://github.com/alvenyuka/kenya-aid-flows/blob/main/Kenya_Aid_Flows.ipynb)

## More projects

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
