# Alven Yuka

Data Scientist, Nairobi. I use Python and SQL to answer money questions: who is likely to repay a loan, which transfers are fraud, and whether aid arrives when it was planned. My focus is credit risk (how likely a loan is to go bad and how much is lost, or PD, LGD and IFRS 9), fraud and development finance.

My finance background comes from my day job. I am a CPA Finalist with three years at GIZ Kenya, where I work as a Finance Specialist managing IFRS-aligned reporting for 12 donor programmes, with zero audit findings across two review cycles. I also rebuilt a budget-variance report in Power BI, cutting its turnaround from three days to two hours.

## Models and data pipelines

| Project | What it does | Data | Result |
|---|---|---|---|
| [Credit Risk Scorecard](https://github.com/alvenyuka/Credit-Risk-Scorecard) ([live demo](https://credit-risk-alven.vercel.app)) | A points-based score that ranks loan applicants by default risk, with a reason for every decline | Home Credit Default Risk: 307,511 applications | Approving only the top 80% of applicants cuts credit losses by 47% (AUC 0.754) |
| [Mobile-Money Fraud Detection](https://github.com/alvenyuka/Fraud-Detection-System) ([live demo](https://fraud-detection-alven.vercel.app)) | Flags fraudulent mobile-money transfers so a fraud team can freeze them | PaySim, simulated: 6.36 million transactions | Caught 2,742 of 2,754 simulated frauds with 3 false alarms; in the last of four time periods, 88.1% of flags were right |
| [Kenya Aid Flows](https://github.com/alvenyuka/kenya-aid-flows) ([results page](https://kenya-aid-flows.vercel.app)) | Measures how much of the aid planned for Kenya arrives in its year (Python, DuckDB, SQL) | IATI via d-portal: 469,065 transactions fetched, years 2010 to 2024 compared | 73% of planned aid arrived in its year, across the 2,901 project-years that could be compared (61% with the UN refugee agency included) |
| [SACCO Stress Test](https://github.com/alvenyuka/SACCO-Stress-Test) | Estimates a Kenyan SACCO's IFRS 9 expected credit loss under three economic scenarios | Synthetic: 2,000 invented loans, no real SACCO data | Loss rises from KES 1.81M (base) to KES 19.27M (severe) |
| [Kiva Microloan Funding Risk](https://github.com/alvenyuka/Kiva-Loans-Microfinance-Analytics) | Ranks new microloans by the risk they never get fully funded | Kiva: 671,205 loans | The riskiest 10% of loans hold 76% of the unfunded dollars |
| [NSE Liquidity Radar](https://github.com/alvenyuka/nse-liquidity-radar) | Ranks Nairobi-listed shares by how likely they are to go a day without trading in the next five (Python, DuckDB, SQL) | NSE daily prices and volumes (Mendeley Data): 68 companies, 2013 to 2024 | Better than a simple rule in all 9 test years (ranking score 0.588 against 0.517 in 2023 to 2024) |

## Financial models, checked by Python

- [Apple Valuation Model](https://github.com/alvenyuka/Apple-DCF-Valuation): an Excel three-statement model and DCF built from Apple's 10-K filings. A separate Python validator re-derives 23 of 23 valuation figures; the base case is $139.50 a share against a $338.40 market price.
- [Stock Portfolio Tracker](https://github.com/alvenyuka/Stock-Portfolio-Tracker-Analytics-Engine): an Excel workbook that tracks a 16-stock paper portfolio from 112 trades; a Python validator rebuilds 55 of 55 figures, exported to a Power BI report. NVIDIA is 45.1% of the portfolio, and a 30% fall in semiconductors would cost $39,480.

## Connect

[Portfolio](https://alven-yuka.vercel.app) · [LinkedIn](https://www.linkedin.com/in/alven-yuka-610b78174/) · [alvenyuka2@gmail.com](mailto:alvenyuka2@gmail.com)
