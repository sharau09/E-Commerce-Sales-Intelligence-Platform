# E-Commerce Sales Intelligence Platform

An educational end-to-end analytics application built with Python, Flask, SQLite, Pandas, SQL and scikit-learn. It explores customer, order and product performance and includes an experimental linear-regression product-sales forecast.

## Features
- Flask dashboard with sales and product KPIs
- SQLite relational database and reusable SQL queries
- Customer, product and sales analysis modules
- Monthly product-sales aggregation and three-step linear-regression extrapolation
- Matplotlib forecast visualizations

## Important forecasting limitation
The current forecasting script fits a simple linear trend on all available monthly observations and extrapolates three points. It does not perform a chronological holdout evaluation, compare against a seasonal-naive baseline, model seasonality, or calculate prediction intervals. Treat forecasts as exploratory demonstrations, not reliable inventory or revenue plans.

## Repository setup

```bash
git clone https://github.com/sharau09/E-Commerce-Sales-Intelligence-Platform.git
cd E-Commerce-Sales-Intelligence-Platform
python -m venv .venv
```

Activate the environment:

**Windows PowerShell**
```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the dashboard:

```bash
python app.py
```

Open http://127.0.0.1:5000.

Generate the sample product forecast:

```bash
python analysis/sales_forecasting.py
```

## Tech stack
Python · Flask · SQLite · SQL · Pandas · scikit-learn · Matplotlib · HTML/CSS

## Data
The repository includes a SQLite database for demonstration. Do not add customer-identifiable or confidential production data to Git. Use synthetic or appropriately licensed data for public demonstrations.

## Author
**Sharau Jagtap** · [GitHub](https://github.com/sharau09)

## Project status
Academic/portfolio prototype. Validate the data, business logic, forecast accuracy and deployment security before using it for operational decisions.
