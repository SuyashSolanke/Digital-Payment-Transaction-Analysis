# Payment Failure Analysis – Bilpay E-Wallet Top-ups

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![Data Cleaning](https://img.shields.io/badge/Focus-Data%20Cleaning-blue)
![Business Analytics](https://img.shields.io/badge/Focus-Business%20Analytics-green)
![Pricing Scenario Modeling](https://img.shields.io/badge/Focus-Pricing%20Scenario%20Modeling-orange)

**Dataset:** [https://zenodo.org/records/17092322](https://zenodo.org/records/17092322)

---


The project uses five related tables:

- `audit_trail` – creation & update timestamps + user IDs
- `customer_information` – customer IDs linked to phone numbers
- `payment_metadata` – payment channel (DUITKU), verification status, payment dates
- `transaction_details` – amount, fees, status, category (VA banks)
- `transaction_identifiers` – invoice / reference / receipt numbers

---

## 1. Executive Summary

This project analyzes ~15,000 Bilpay e-wallet top-up transactions to understand payment success/failure patterns, fee impact, and user behavior. The main finding: a flat fee of IDR 4,500 makes many small top-ups unprofitable. By modeling two alternative pricing policies, the analysis shows how the business can either cut costs on micro-transactions or increase fee revenue by more than 80%.

---

## 2. Business Problem

Bilpay processes top-ups through virtual accounts (BRI, Mandiri, BNI) via the DUITKU payment gateway. Many transactions end up as **“Expired”**, and the company pays a fixed fee (IDR 500 internal + IDR 4,000 external) on every attempt — including failed ones.

Key questions the business needed answers to:

- How many transactions are failing or expiring?
- Are small top-ups (< IDR 50,000) costing more in fees than they bring in value?
- When do users top up the most (hour of day / day of week)?
- What pricing changes would improve profitability?

---

## 3. Methodology

1. **Data ingestion** – Loaded 5 CSV files into a SQLite database for easy joining and querying.
2. **Data cleaning** – Converted timestamps to datetime, checked nulls, standardized status fields.
3. **Exploratory analysis** – Calculated volume, success/expiry rates, average transaction values, and hourly/daily trends.
4. **Fee impact analysis** – Measured how much the flat IDR 4,500 fee costs the business, especially on micro-transactions.
5. **Scenario modeling** – Simulated two new pricing policies and compared them against the current flat-fee model.

### Sample Code – Loading Data into SQLite

```python
csv_path = r"E:\Data Analysis Projects\Payment Failure Analysis\Dataset"
db_path = os.path.join(csv_path, "payment_analysis.db")
conn = sqlite3.connect(db_path)

csv_files = glob.glob(os.path.join(csv_path, "*.csv"))
for file_path in csv_files:
    table_name = os.path.splitext(os.path.basename(file_path))[0]
    df = pd.read_csv(file_path)
    df.to_sql(table_name, conn, if_exists="replace", index=False)
    print(f"Success: Created table {table_name}")
conn.close()
```

### Sample Code – Datetime Conversion

```python
df_audit_trail['created_at'] = pd.to_datetime(df_audit_trail['created_at'], utc=True)
df_audit_trail['updated_at'] = pd.to_datetime(df_audit_trail['updated_at'], utc=True)
```

### Sample Code – Scenario Modeling

```python
FLAT_FEE = 4500

# Scenario A: Block micro-transactions (< IDR 50k)
df_transaction_details['saved_fee_scenario_a'] = np.where(
    df_transaction_details['net_amount'] < 50000, FLAT_FEE, 0
)

# Scenario B: 1.5% tiered fee
df_transaction_details['simulated_fee_scenario_b'] = (
    df_transaction_details['net_amount'] * 0.015
)
```

---

## 4. Skills Demonstrated

- Python (Pandas, NumPy, SQLite3)
- Data cleaning & type conversion
- SQL-style analysis with Pandas + SQLite
- Time-series / trend analysis (hourly & daily patterns)
- Business scenario modeling & what-if analysis
- Clear communication of insights for non-technical stakeholders

---

## 5. Results & Business Recommendations

### Key Findings

- **15,060** total transactions analyzed
- Peak activity: **10:00 AM** (3,524 txns) and **12:00 PM** (2,900 txns)
- Surprising late-night peak at **2:00 AM** (2,311 txns)
- Peak hours (8 AM–5 PM) = 54% of volume; Off-peak = 46%
- Average transaction value almost identical in peak vs off-peak (~IDR 541k)
- Many micro-transactions (< IDR 50,000) generate high relative fee cost

### Scenario Comparison

| Metric | Current (Flat IDR 4,500) | Scenario A (Min IDR 50k) | Scenario B (1.5% Fee) |
| :--- | :---: | :---: | :---: |
| **Transactions impacted** | 15,060 | 3,111 | 15,060 |
| **Fee revenue / cost** | IDR 67.77 M | Saves IDR 14.00 M | IDR 123.82 M |
| **Net difference vs current** | — | +14.00 M (cost saved) | +56.05 M (+82.7%) |

### Recommendations

1. **Introduce a minimum top-up of IDR 50,000** to eliminate low-margin micro-transactions and save ~IDR 14 million in gateway fees.
2. **Or switch to a percentage-based fee (1.5%)** to increase fee revenue by ~83% while keeping the service open to all transaction sizes.
3. Investigate the high volume of “Expired” transactions — improve payment timeout handling or user reminders.
4. Monitor the 2 AM traffic spike; it may indicate specific user segments (shift workers, overseas users, etc.).

---

## 6. Next Steps

- Build a simple dashboard (Streamlit / Power BI) for real-time monitoring of success vs expired rates.
- Add customer-level analysis (repeat users, high-value users, phone-number patterns).
- Test the recommended pricing changes in a limited A/B experiment.
- Enrich the dataset with actual success/failure reason codes from the payment gateway.

---

**Tools used:** Python, Pandas, NumPy, SQLite, Jupyter Notebook  
**Dataset source:** [Zenodo – Payment Analysis Dataset](https://zenodo.org/records/17092322)
