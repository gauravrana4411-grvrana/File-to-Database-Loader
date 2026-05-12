# File to Database Loader

## Project Overview

The **File to Database Loader** project is a Python-based ETL utility designed to automate the process of loading CSV files into a MySQL database. The application scans a folder containing CSV files, reads the data using Pandas, and dynamically creates database tables using SQLAlchemy.

This project demonstrates practical skills in:

- Python automation
- Database integration
- ETL pipeline development
- Data engineering fundamentals
- File handling and data loading

---


## S — Situation

In many organizations, business data is stored in CSV files generated from different systems such as ERP platforms, HR systems, inventory tools, and reporting software.

Manually importing these CSV files into a database is:

- Time-consuming
- Error-prone
- Difficult to maintain
- Inefficient for large datasets

The challenge was to create a reusable and automated solution that could load multiple CSV files into a MySQL database with minimal manual effort.

---

## T — Task

The goal of this project was to:

- Build a reusable Python-based ETL utility
- Automatically detect CSV files from a folder
- Read and process data efficiently
- Connect Python with MySQL
- Dynamically create database tables
- Load data into MySQL tables automatically
- Reduce manual database import work

The project also aimed to improve:

- Scalability
- Automation
- Data loading performance
- Code maintainability

---

## A — Action

To achieve the objective, the following steps were implemented:

### 1. Database Configuration

A `config.ini` file was created to securely store MySQL database credentials.

```ini
[mysql]
user = root
password = admin@123
host = localhost
port = 3306
database = mysql_db
```

---

### 2. SQLAlchemy Engine Creation

The project uses SQLAlchemy with PyMySQL to establish a database connection.

```python
from sqlalchemy import create_engine
```

A reusable `get_engine()` function was created to:

- Read credentials from `config.ini`
- Generate a database connection URL
- Create a SQLAlchemy engine

---

### 3. CSV File Detection

Python `os.listdir()` was used to scan the `data/` directory.

```python
for file in os.listdir(data_dir):
```

This allows the project to automatically process multiple CSV files.

---

### 4. Reading CSV Files

Pandas was used to read CSV files into DataFrames.

```python
df = pd.read_csv(os.path.join(data_dir, file))
```

Benefits:

- Fast data processing
- Structured tabular handling
- Easy integration with SQL databases

---

### 5. Dynamic Table Creation

The project automatically creates MySQL tables using:

```python
df.to_sql(table_name, con=engine, if_exists='replace', index=False, method='multi')
```

Features:

- Automatic table generation
- Bulk insertion support
- Table replacement capability
- Faster multi-row insertion

---

### 6. Main Execution File

The `main.py` file acts as the project entry point.

```python
from loader import load_files_to_db

if __name__ == '__main__':
    load_files_to_db('data/')
```

This starts the ETL loading process.

---

## R — Result

The project successfully:

- Automated CSV-to-MySQL data loading
- Reduced manual import effort
- Improved processing speed
- Enabled dynamic table creation
- Supported multiple CSV files automatically
- Simplified ETL workflows

### Key Outcomes

| Feature | Result |
|---|---|
| Automation | CSV files loaded automatically |
| Scalability | Multiple files supported |
| Database Integration | MySQL connected successfully |
| Performance | Faster bulk insertion using `method='multi'` |
| Maintainability | Modular reusable code structure |

---

# Project Structure

```text
File to Database Loader/
│
├── data/
│   ├── employee.csv
│   ├── users.csv
│
├── loader.py
├── main.py
├── config.ini
├── README.md
```

---

# Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | CSV data processing |
| SQLAlchemy | Database ORM and connection |
| PyMySQL | MySQL connector |
| MySQL | Relational database |
| ConfigParser | Reading configuration files |

---

# Installation

## Install Required Packages

```bash
pip install pandas sqlalchemy pymysql
```

---

# How to Run the Project

## Step 1: Start MySQL Server

Ensure MySQL service is running.

---

## Step 2: Create Database

```sql
CREATE DATABASE mysql_db;
```

---

## Step 3: Add CSV Files

Place CSV files inside the `data/` folder.

---

## Step 4: Run the Project

```bash
python main.py
```

---

# Sample Output

```text
Loading employee.csv into table employee
Loading department.csv into table department
```

---

# Key Learning Outcomes

This project helped in understanding:

- ETL pipeline fundamentals
- Python database integration
- SQLAlchemy engine creation
- CSV file automation
- Dynamic database table creation
- Data engineering workflow concepts

---

# Conclusion

The File to Database Loader project is a practical ETL automation solution that demonstrates how Python can be used to efficiently load structured CSV data into a MySQL database.

The project highlights automation, scalability, modular coding practices, and real-world data engineering concepts using Python and SQL technologies.

