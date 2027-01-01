# Extracting and Visualizing Stock Data

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square) ![Jupyter](https://img.shields.io/badge/Jupyter-555555?style=flat-square) ![Pandas](https://img.shields.io/badge/Pandas-555555?style=flat-square)

Notebook that collects Tesla (TSLA) and GameStop (GME) share prices and quarterly revenue, then plots them together.

It is my solution to a lab from IBM's Data Analyst coursework (Skills Network); the lab text and template belong to IBM.

## What it does

- Downloads price history with `yfinance`.
- Scrapes quarterly revenue with `requests`, BeautifulSoup and `pandas.read_html`.
- Cleans the revenue values and plots price and revenue with Matplotlib (data up to June 2021).

## Run it

```bash
pip install yfinance pandas requests beautifulsoup4 html5lib lxml matplotlib nbformat jupyter
jupyter notebook notebooks/tesla-gamestop-stock-dashboard.ipynb
```

---

**Mohab Ahmed** · Junior Data Analyst | Data Analysis Instructor | PL-300

[LinkedIn](https://www.linkedin.com/in/mohabhigazy) · [More projects](https://github.com/Mohab209)
