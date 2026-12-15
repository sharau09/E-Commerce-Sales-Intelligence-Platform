# E-Commerce Sales Intelligence Platform

[![CI](https://github.com/sharau09/E-Commerce-Sales-Intelligence-Platform/actions/workflows/quality.yml/badge.svg)](https://github.com/sharau09/E-Commerce-Sales-Intelligence-Platform/actions/workflows/quality.yml)

An end-to-end analytics prototype built with Flask, SQLite, Pandas and scikit-learn. It explores order, customer and product performance through a web dashboard, reusable SQL analysis and an experimental product-sales forecast.

## Features
- Flask dashboard for sales and product KPIs.
- SQLite database-backed data workflow.
- Customer, product and order analysis.
- Monthly product-sales aggregation.
- Simple linear-regression extrapolation for a short forecast horizon.
- Matplotlib visualizations for sales and forecast trends.

## Run locally
```bash
git clone https://github.com/sharau09/E-Commerce-Sales-Intelligence-Platform.git
cd E-Commerce-Sales-Intelligence-Platform
python -m venv .venv
```
Activate the environment, then:
```bash
pip install -r requirements.txt
python app.py
```
Open http://127.0.0.1:5000.

Generate the product forecast:
```bash
python analysis/sales_forecasting.py
```

## Tech
Python · Flask · SQLite · SQL · Pandas · scikit-learn · Matplotlib · HTML/CSS

## Forecasting limitations
The current script fits a linear trend on the available monthly observations and extrapolates three points. It does not perform chronological holdout evaluation, compare with a seasonal-naive baseline, model seasonality or calculate prediction intervals. Treat forecasts as exploratory examples, not dependable revenue or inventory plans.

## Data handling
The committed database and datasets are demonstration assets. Do not add customer-identifiable or confidential production records to Git. Use synthetic or appropriately licensed data for public demonstrations.

## Author
**Sharau Jagtap** · [GitHub](https://github.com/sharau09)
