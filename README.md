# Banking Client Analytics: EDA and Power BI Dashboard

End-to-end analysis of a 3,000-client banking dataset: exploratory data analysis in Python, an interactive Power BI dashboard for loan and deposit analysis, and a written report and slide deck summarising the findings.

> **Data note:** The dataset is a sample/synthetic banking dataset used for learning and portfolio purposes. It contains no real customer information. *(Edit this line to state the real source, for example "from Kaggle / provided in a course".)*

## Business problem

Banks need to understand client profiles to manage lending risk. This project looks at how income, age, nationality, relationship type and advisor relate to loans, deposits and risk weighting, so lending decisions can be grounded in client data.

## Repository structure

```
banking-risk-analytics/
├── README.md
├── data/
│   ├── Banking.csv                  # main table, 3,000 rows x 25 columns
│   ├── gender.csv                   # lookup: GenderId -> Gender
│   ├── banking-relationships.csv    # lookup: BRId -> Retail / Institutional / Private Bank / Commercial
│   └── investment-advisors.csv      # lookup: IAId -> advisor name
├── notebooks/
│   └── Bank_EDA.ipynb               # final EDA notebook
├── dashboard/
│   ├── Banking_Dashboard.pbix       # Power BI report
│   └── screenshots/                 # exported PNGs of each page
├── reports/
│   ├── Banking_Report.docx          # written report
│   └── Banking_Presentation.pptx    # slide deck
└── .gitignore
```

## Dataset

`Banking.csv` has one row per client. Key columns:

| Group | Columns |
|---|---|
| Identity | Client ID, Name, Age, Location ID, Nationality, Occupation, Joined Bank |
| Relationship | Banking Contact, Fee Structure, Loyalty Classification, BRId, IAId, GenderId |
| Income and savings | Estimated Income, Superannuation Savings |
| Credit | Amount of Credit Cards, Credit Card Balance, Bank Loans, Business Lending, Risk Weighting |
| Deposits | Bank Deposits, Checking Accounts, Saving Accounts, Foreign Currency Account, Properties Owned |

`BRId`, `GenderId` and `IAId` are foreign keys into the three small lookup tables.

## Approach

**1. Exploratory analysis (Python: pandas, matplotlib, seaborn)**
- Checked shape, data types, missing values and summary statistics
- Parsed `Joined Bank` dates
- Created an `Income Band` feature (Low < 100k, Mid < 300k, High 300k+)
- Univariate and bivariate distributions, correlation heatmap, and scatter plots of key pairs (e.g. deposits vs savings, age vs superannuation)

**2. Dashboard (Power BI)**
- Star-style model: client table joined to gender, relationship and advisor lookups
- New columns: Engagement Days (`DATEDIFF`), Income Band, Processing Fees by fee tier
- Measures: Total Clients (`DISTINCTCOUNT`), Total Loan (bank loan + business lending + credit card balance), Total Deposit, Total Fees (`SUMX`)
- Pages: Home, Summary, Loan Analysis, Deposit Analysis, Drill Through

**3. Reporting**
- Written report documenting the problem, data cleaning, DAX measures and KPIs
- Slide deck with findings by income band and nationality

## Key findings

Replace these with the results you have confirmed in your own notebook and dashboard. Examples of the kind of statements the analysis supports:

- Bank Deposits correlate strongly with Checking, Saving and Foreign Currency balances, so clients who hold large balances tend to hold them across account types.
- Loan volume differs by income band and by nationality group (see the Loan Analysis page).
- Age and income show moderate correlation with savings and superannuation balances.

## Dashboard preview

![Home](dashboard/screenshots/home.png)
![Loan Analysis](dashboard/screenshots/loan-analysis.png)

## How to run

#Notebook
```bash
git clone https://github.com/<your-username>/banking-risk-analytics.git
cd banking-risk-analytics
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook notebooks/Bank_EDA.ipynb
```
The notebook reads `../data/Banking.csv`.

**Dashboard**: open `dashboard/Banking_Dashboard.pbix` in Power BI Desktop (Windows). If prompted, point the data source to the files in `data/`.

## Tools

Python, pandas, NumPy, matplotlib, seaborn, Jupyter, Power BI (DAX), Excel

## Author
Vinayak Pandey . [LinkedIn](https://www.linkedin.com/in/vinayak-pandey-8514ba2bb/) · [Email](mailto:vinayakishere22@gmail.com)
