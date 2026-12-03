\# Mutual Fund Analytics



\## Project Overview

Mutual Fund Analytics is a data analytics project developed as part of an internship. It analyzes mutual fund performance, investor transactions, SIP inflows, risk indicators, and fund-house statistics using Python, SQL, Streamlit, and Power BI.



\## Objectives

\- Analyze mutual fund NAV and historical performance.

\- Calculate returns and performance indicators.

\- Explore investor transactions and SIP trends.

\- Analyze risk and portfolio diversification.

\- Build interactive dashboards for insights and comparison.



\## Key Features

\- Data ingestion and cleaning

\- Exploratory data analysis

\- SQLite database integration

\- Fund performance analytics

\- Risk analysis and VaR/CVaR

\- Investor cohort and SIP continuity analysis

\- Fund scorecard and recommendation analysis

\- Interactive Streamlit dashboard

\- Power BI dashboard with five report pages



\## Technology Stack

\- Python

\- Pandas and NumPy

\- Matplotlib

\- SQLite

\- Streamlit

\- Power BI

\- Jupyter Notebook

\- Git and GitHub



\## Dashboard Pages

1\. Industry Overview

2\. Fund Performance

3\. Risk Analysis

4\. Investor Analytics

5\. SIP Analytics



\## Project Structure

```text

Mutual\_Fund\_Analytics/

├── dashboard/

│   └── app.py

├── database/

│   └── bluestock\_mf.db

├── data/

│   ├── raw/

│   └── processed/

├── notebooks/

├── reports/

├── requirements.txt

├── Performance\_Analytics.ipynb

└── README.md

```



\## Installation and Setup



Clone the repository:



```bash

git clone https://github.com/Jaychand12/Mutual\_Fund\_Analytics.git

cd Mutual\_Fund\_Analytics

```



Create and activate a virtual environment:



```bash

python -m venv venv

```



Windows:



```powershell

venv\\Scripts\\activate

```



Install dependencies:



```bash

python -m pip install -r requirements.txt

```



Run the Streamlit dashboard:



```bash

python -m streamlit run dashboard/app.py

```



\## Dashboard

Live application:  

https://jaychand12-mutual-fund-analytics-dashboardapp-axfe6s.streamlit.app/



\## Disclaimer

This project is for educational and analytical purposes only. The results should not be treated as investment advice. Historical performance does not guarantee future returns.



