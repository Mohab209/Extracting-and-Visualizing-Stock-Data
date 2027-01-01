# Extracting and Visualizing Stock Data

Notebook that collects Tesla (TSLA) and GameStop (GME) share prices and quarterly revenue, then plots them together.

It is my solution to a lab from IBM's Data Analyst coursework (Skills Network); the lab text and template belong to IBM.

## What it does

- Downloads price history with `yfinance`.
- Scrapes quarterly revenue with `requests`, BeautifulSoup and `pandas.read_html`.
- Cleans the revenue values and plots price and revenue with Matplotlib (data up to June 2021).

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/tesla-gamestop-stock-dashboard.ipynb
```
