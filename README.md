# Retail Orders JSON ETL Pipeline

## Overview
This project demonstrates an end-to-end ETL (Extract, Transform, Load) pipeline using Python, Pandas, SQL Server, SQLAlchemy, and SQL queries. The pipeline extracts nested retail order data from a JSON file, transforms it into relational datasets, and loads the processed data into SQL Server for analysis.

## Project Workflow
1. Extract nested JSON data.
2. Clean and transform the data using Pandas.
3. Normalize the data into Orders, Customers, and Products tables.
4. Export processed CSV files.
5. Load the data into SQL Server.
6. Perform business analysis using SQL queries.

## Dataset
- Input: `data/raw/orders_ETL.json`
- Output:
  - `data/processed/orders.csv`
  - `data/processed/customers.csv`
  - `data/processed/products.csv`

## Technologies Used
- Python
- Pandas
- SQL Server
- SQLAlchemy
- PyODBC
- Jupyter Notebook

## ETL Process

### Data Extraction
- Imported nested retail order data from a JSON file.
- Parsed hierarchical customer and product information.

### Data Transformation
- Flattened nested JSON into relational tables.
- Removed duplicates.
- Standardized column names.
- Handled missing values.
- Converted data types.

### Data Loading
- Exported cleaned data as CSV files.
- Loaded processed tables into SQL Server.

## Database Schema
- Orders
- Customers
- Products

## SQL Analysis
Sample analyses include:
- Total Sales
- Orders by Customer
- Product Performance
- Category-wise Sales
- Daily Sales Trend

## Project Structure

```
Retail-Orders-JSON-ETL/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
├── sql/
├── images/
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## How to Run

1. Clone the repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `notebooks/project.ipynb`.
4. Execute all notebook cells.
5. Run SQL queries from `sql/sql_queries.sql`.

## Future Improvements
- Automate execution using a Python script.
- Add logging.
- Integrate Power BI dashboard.
- Schedule the ETL pipeline.
