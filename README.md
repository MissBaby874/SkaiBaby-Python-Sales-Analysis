# SkaiBaby Python Sales Analysis

![Python](https://img.shields.io/badge/Python-3.11-blue)
![SQL](https://img.shields.io/badge/SQL-Database-orange)
![License](https://img.shields.io/badge/License-MIT-green)

## Project Overview
**SkaiBaby Python Sales Analysis** is a portfolio-ready project that demonstrates how to **automate business reporting** using **Python and SQL**.  

The project connects to a **sales database** containing customers, services, and sales records, and generates:

- **Summary reports** (CSV/Excel)  
- **Visual charts** for insights such as sales by service, sales by customer, and revenue trends over time  

This project highlights your ability to:

- Design **reproducible workflows**  
- Use **Python for data analysis and visualization**  
- Work with **SQL databases programmatically**  
- Create **professional outputs** for decision-making  

It’s designed to **show employers and bursaries** that you can not only manage data, but also **analyze it, automate reports, and present actionable insights** — bridging business and technology effectively.

---

## Folder Structure
SkaiBaby-Python-Sales-Analysis/
├── sql/
│   ├── create_tables.sql      # Creates SB_CUSTOMERS, SB_SERVICES, SB_SALES
│   └── insert_sample_data.sql # Inserts sample data
├── scripts/
│   └── analyze_sales.py       # Python script to automate sales analysis
├── output/
│   ├── sales_summary.csv      # Generated CSV reports
│   └── charts/                # Generated charts images
├── screenshots/
│   └── python_report.png      # Screenshots of Python outputs
└── README.md                  # Project documentation

---

## Tools & Technologies Used
- **Python** – Automation, data analysis, and visualization  
- **SQL (DDL & DML)** – Database design and data manipulation  
- **Pandas & Matplotlib** – Data processing and charts  
- **GitHub** – Version control and portfolio showcase  

---

## Database Design
The Python script connects to three main tables:

1. **`SB_CUSTOMERS`** – Stores customer information  
   - Columns: `customer_id`, `full_name`, `phone`, `email`, `created_at`

2. **`SB_SERVICES`** – Stores available services  
   - Columns: `service_id`, `service_name`, `price`

3. **`SB_SALES`** – Tracks sales made to customers  
   - Columns: `sale_id`, `customer_id`, `service_id`, `sale_date`, `amount`  
   - Foreign Keys:
     - `customer_id` → `SB_CUSTOMERS(customer_id)`  
     - `service_id` → `SB_SERVICES(service_id)`  

This relational design ensures **data integrity** and allows **accurate business reporting**.

---

## How to Run

1. **Create the database** (or use existing Project 2 database):
   - Run `create_tables.sql` → creates tables  
   - Run `insert_sample_data.sql` → inserts sample data  

2. **Run the Python script**:
   - Install dependencies:
     ```bash
     pip install pandas matplotlib
     ```
   - Run:
     ```bash
     python scripts/analyze_sales.py
     ```
   - This will:
     - Generate CSV reports in `output/`
     - Generate charts in `output/charts/`
     - Provide quick business insights

3. **Optional:** Take screenshots for portfolio use and save in `screenshots/`.

---

## Application Screenshots

### Python Sales Report
![Python Report](screenshots/python_report.png)

---

## Summary & Skills Demonstrated
This project demonstrates:

- ✅ **Python automation skills** – connecting to SQL, processing data, generating reports  
- ✅ **Data analysis proficiency** – grouping, summing, merging, and visualizing data  
- ✅ **SQL skills** – table creation, foreign keys, sample data  
- ✅ **Professional workflow** – structured folders, reproducible scripts, screenshots for GitHub  
- ✅ **Portfolio-ready** – clean, organized, employer-ready  

This shows you can **bridge business and technology**, turning raw data into **actionable insights**.

---

## License
MIT License
