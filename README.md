# Fraud Risk Pattern Detection — PaySim Transactions

> **Business question:** *Where does fraud concentrate, how big is the exposure, and does the system catch it?*

An analytics project that profiles fraud in a mobile-money transaction dataset (PaySim): which transaction types it hits, how large it is, whether higher amounts are riskier, and how well the system's own fraud flag performs.

---

## 1. Dashboard

![Dashboard](dashboard.png)


| Panel | Question it answers |
|---|---|
| KPI cards | How big is the problem overall? |
| Common Transaction Types | What does normal activity look like? |
| Fraud Rate and Fraud Amount by Transaction Type | Where does fraud concentrate? |
| Detection (Detected vs Missed Fraud) | Does the system catch it? |
| Fraud Exposure Trend | How does fraud value move over time (by hourly `step`)? |
| Fraud Rate by Amount Band | Are high-value transactions more susceptible? |

---

## 2. Dataset

| Item | Value |
|---|---|
| Source | PaySim synthetic mobile-money simulator |
| Rows analysed | 1,048,575 transactions |
| Coverage | `step` 1 → 95 (each step = 1 hour, so ~4 days) |
| Fraud labels | `isFraud` (ground truth), `isFlaggedFraud` (the system's own flag) |

**Columns:** `step`, `type`, `amount`, `nameOrig`, `oldbalanceOrg`, `newbalanceOrig`, `nameDest`, `oldbalanceDest`, `newbalanceDest`, `isFraud`, `isFlaggedFraud`

**Data quality checks:** no nulls, no duplicate rows, no zero/negative amounts.

> **Scope note:** this is a slice of the full PaySim dataset (≈ 6.36M rows), not the whole thing. Every number below describes this slice only.

---

## 3. Tools

- **Power Query** — cleaning and shaping
- **Tableau** — calculated fields and dashboard

---

## 4. KPIs

| KPI | Definition | Value |
|---|---|---|
| Total Transactions | count of rows | **1,048,575** |
| Total Transaction Value | sum of `amount` | **$166.4B** |
| Fraud Transactions | count where `isFraud = 1` | **1,142** |
| Fraud Rate | fraud transactions ÷ total transactions | **0.109%** |
| Fraud Amount / Exposure | sum of `amount` where `isFraud = 1` | **$1,362M** |

All values were re-computed independently from the raw CSV and match the dashboard.

> **Exposure vs. loss:** exposure is the value of all fraudulent transactions. Actual *loss* is only the part that was **not** stopped. Because the system stopped none of it (see §5.5), loss equals exposure here.

---

## 5. Analysis and findings

### 5.1 Transaction mix and fraud by type
Share of all transactions by type:

| Type | Share of transactions |
|---|---:|
| CASH_OUT | 35.63% |
| PAYMENT | 33.75% |
| CASH_IN | 21.66% |
| TRANSFER | 8.27% |
| DEBIT | 0.68% |

Fraud by type:

| Type | Transactions | Fraud count | Fraud rate | Fraud amount |
|---|---:|---:|---:|---:|
| TRANSFER | 86,753 | 564 | **0.65%** | $682M |
| CASH_OUT | 373,641 | 578 | 0.15% | $680M |
| PAYMENT | 353,873 | 0 | 0% | $0 |
| CASH_IN | 227,130 | 0 | 0% | $0 |
| DEBIT | 7,178 | 0 | 0% | $0 |

- Fraud exists **only** in `TRANSFER` and `CASH_OUT`, split almost 50/50 by count and by value.
- `TRANSFER` is the riskiest type per transaction (about 4× the rate of `CASH_OUT`) even though it is only 8% of volume.

### 5.2 Are high-value transactions more susceptible?
**Yes — strongly.**

| Amount band | Transactions | Fraud | Fraud rate |
|---|---:|---:|---:|
| ≤ 100K | 575,966 | 309 | 0.05% |
| 100K – 500K | 415,986 | 363 | 0.09% |
| 500K – 1M | 38,718 | 137 | 0.35% |
| 1M – 2M | 14,679 | 133 | 0.91% |
| 2M – 3M | 2,622 | 68 | 2.59% |
| 3M – 5M | 518 | 56 | 10.8% |
| > 5M | 86 | 76 | **88.4%** |

- Seven wider bands are used on purpose: very fine bins contain only a handful of transactions and produce misleading 0% / 100% points. The >5M band has only 86 transactions, so show counts next to rates.
- Median fraud amount is **$353K** versus **$76K** for legitimate transactions.
- Transactions ≥ $1M are 1.7% of volume but carry **84% of all fraud value**.

### 5.3 What does a fraudulent transaction look like?
*Supporting analysis computed directly from the data; not shown on the dashboard.*

Among `TRANSFER` / `CASH_OUT`:

- **97.1%** of fraud drains the sender's account completely (`amount = oldbalanceOrg` and `newbalanceOrig = 0`). In this data, **0%** of legitimate transactions do.
- Fraud usually follows the pattern *TRANSFER to a destination account, then an immediate CASH_OUT of the same amount.*
- 64% of fraud goes to a destination account whose balance was zero before the transaction.

### 5.4 Time pattern
- Fraud runs at roughly **12 incidents per hour** with no upward trend over the window.
- The Fraud Exposure Trend chart is plotted per `step` (one step = one hour).
- Fraud **value** per hour is spiky (peaks of $60M+), driven by a few very large transactions rather than by a rising count.

### 5.5 Detection performance
Question: *Of the actual fraud, how many did the system detect?*

- The dashboard compares **Detected Fraud** (`isFraud = 1` and `isFlaggedFraud = 1`) with **Missed Fraud** (`isFraud = 1` and `isFlaggedFraud = 0`).
- `isFlaggedFraud = 1` appears on **0 rows** in this dataset.
- Therefore: **detected = 0 / 1,142 → detection rate (recall) = 0%**, and all $1,362M of fraud went through.
- The built-in flag is documented as a simple "large transfer" rule, and it never fired here.

For comparison, two simple rules evaluated on the same data (supporting analysis, not on the dashboard):

| Rule | Fraud caught | False alarms | Comment |
|---|---:|---:|---|
| `TRANSFER` with amount > 200,000 | 350 of 564 fraud transfers (62%) | 65,057 legitimate transfers | Precision ≈ 0.5% — would swamp analysts |
| Sender account fully drained (`TRANSFER`/`CASH_OUT`) | 1,109 of 1,142 (97%) | 0 | Very strong, but see caveat below |

---

## 6. Key takeaways

1. Fraud is rare (0.11% of transactions) but expensive: **$1.36B** of exposure on $166B of volume.
2. Risk is concentrated: **only `TRANSFER` and `CASH_OUT`** ever contain fraud.
3. **Amount is the strongest single signal** — above $5M, almost every transaction is fraud.
4. Account-draining behaviour separates fraud from legitimate activity almost perfectly in this dataset.
5. The existing flag detected **nothing**; a rules-based check on balance behaviour would have caught about 97%.

---

## 7. Limitations 

- **PaySim is synthetic.** Fraud is injected by the simulator at an almost constant hourly rate regardless of how many legitimate transactions occur. This is why some hours have only fraud rows, and why per-hour fraud *rate* is not meaningful. Use fraud *counts* and *amounts* for time analysis.
- The near-perfect separation in §5.3 is a property of the simulator. Real-world fraud will not be this clean.
- The dataset covers only ~4 days (a slice of the full set), so no conclusion about long-term trends is possible.
- Customer IDs are almost all unique (1,048,317 distinct senders in 1,048,575 rows), so "most active customers" analysis has no meaningful signal.

---

**Author:** Ali — Data Analyst | [GitHub](https://github.com/ali-0128) | [Portfolio](https://ali-0128.github.io/Portfolio)
