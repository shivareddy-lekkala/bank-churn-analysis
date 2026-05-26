# 🏦 Bank Customer Churn Analysis

## 📌 Project Overview
This project analyzes customer churn behavior for a retail bank 
using Python, SQL, and Power BI. The goal is to identify key 
drivers of churn, segment customers by value, and help the bank 
take proactive retention decisions.

---

## 🛠️ Tools & Technologies
| Tool | Purpose |
|------|---------|
| Python (Pandas, Matplotlib, Seaborn) | Data cleaning, EDA, visualization |
| SQL (SQLite) | Business queries and segmentation |
| Power BI | Interactive dashboard |
| GitHub | Version control and project hosting |

---

## 📂 Project Structure

bank-churn-analysis/
│
├── code/
│   └── Bank_churn_analysis.ipynb   ← cleaning, EDA, RFM
│
├── data/
│   ├── Churn_Modelling.csv          ← original raw data
│   ├── Cleaned_Churn_Modelling.csv  ← cleaned version
│   └── rfm_segmented.csv            ← RFM scored data
│
├── outputs/
│   ├── Churn distribution.png
│   ├── Age Distribution - Churned vs Retained.png
│   ├── Balance Distribution - Churned vs Retained.png
│   ├── Churn rate by geography.png
│   ├── Churn Rate by Gender.png
│   ├── Churn Rate - Active vs Inactive Members.png
│   ├── Churn rate by Number of Products.png
│   ├── Customer segments - Rfm Analysis.png
│   └── Churn Rate by RFM Segment.png
│
├── visualization/
│   └── bank_churn_dashboard.pbix    ← Power BI dashboard
│
└── README.md

---

## 📊 Dataset
- **Source:** Kaggle — Bank Customer Churn Prediction
- **Size:** 10,000 rows × 14 columns
- **Target column:** `Exited` (1 = Churned, 0 = Retained)
- **Domain:** Banking / BFSI

---

## 🔍 Week 1 — Data Cleaning & SQL Analysis

### Cleaning Steps
- Removed identifier columns: RowNumber, CustomerId, Surname
- Encoded Gender column: Male → 1, Female → 0
- Kept Geography as plain text for readability
- Flagged zero-balance customers as business risk signal
- Saved cleaned dataset separately — raw data preserved

### SQL Queries
5 business queries written in SQLite:
1. Overall churn rate
2. Churn rate by geography
3. Churn rate by gender
4. Average credit score, age, balance — churned vs retained
5. High-risk customer segment count

### Key Findings
| Metric | Value |
|--------|-------|
| Total Customers | 10,000 |
| Churned Customers | 2,037 |
| Overall Churn Rate | 20.37% |
| Highest Churn Country | Germany (32%) |
| Lowest Churn Country | France (16%) |
| Zero Balance Customers | 3,617 (36%) |

---

## 📈 Week 2 — Exploratory Data Analysis

### Analysis Performed
- Univariate analysis — churn distribution, age, balance
- Bivariate analysis — churn by geography, gender,
  activity status, number of products
- Correlation heatmap across all numerical features

### Key Findings
| Finding | Detail |
|---------|--------|
| Age | Churned customers significantly older (avg 45 vs 37) |
| Activity | Inactive members churn at 27% vs 14% for active |
| Products | Customers with 3-4 products churn at very high rates |
| Geography | Germany churn 2x higher than France and Spain |
| Gender | Female customers churn more than males |

### Charts Generated
![Churn Distribution](outputs/Churn%20distribution.png)
![Age Distribution](outputs/Age%20Distribution%20-%20Churned%20vs%20Retained.png)
![Churn by Geography](outputs/Churn%20rate%20by%20geography.png)
![Churn by Gender](outputs/Churn%20Rate%20by%20Gender.png)
![Active vs Inactive](outputs/Churn%20Rate%20-%20Active%20vs%20Inactive%20Members.png)
![Churn by Products](outputs/Churn%20rate%20by%20Number%20of%20Products.png)

---

## 👥 Week 3 — RFM Customer Segmentation

### Method
Scored every customer 1-3 on 3 dimensions using SQL:
- **R (Recency)** — Is customer active? (IsActiveMember)
- **F (Frequency)** — How many products? (NumOfProducts)
- **M (Monetary)** — Account balance? (Balance)

Combined scores assigned customers to 4 segments.

### Results
| Segment | Customers | Churn Rate |
|---------|----------|-----------|
| High Value | 2,641 | 15.1% |
| Mid Value | 4,960 | 20.5% |
| At Risk | 2,343 | 24.8% |
| Lost | 56 | 75.0% |

### Key Finding
At-Risk and Lost segments together drive the majority of 
churn. These 2,399 customers are the bank's most urgent 
retention targets.

![RFM Segments](outputs/Customer%20segments%20-%20Rfm%20Analysis.png)
![Churn by Segment](outputs/Churn%20Rate%20by%20RFM%20Segment.png)

---

## 📊 Week 4 — Power BI Dashboard

### Dashboard Structure
2-page interactive dashboard built in Power BI Desktop.

**Page 1 — Executive Summary**
- Total Customers: 10,000
- Churned Customers: 2,037
- Overall Churn Rate: 20.37%
- At Risk Customers: 2,343
- Churn by country, age group, overall distribution

**Page 2 — RFM Customer Segments**
- High Value: 2,641 customers (15.1% churn)
- Mid Value: 4,960 customers (20.5% churn)
- At Risk: 2,343 customers (24.8% churn)
- Lost: 56 customers (75.0% churn)
- Segment distribution by geography
- Interactive slicers by Age, Gender, Geography

---

## 💡 Business Recommendations

1. **Germany needs urgent attention** — churn rate 32%,
   nearly 2x France and Spain. Investigate pricing,
   service quality and product fit in German market.

2. **50-60 age group is highest risk** — 56% churn rate.
   Bank should create targeted retention offers and
   dedicated relationship managers for this segment.

3. **At-Risk segment is biggest opportunity** — 2,343
   customers at 24.8% churn. Proactive outreach with
   personalised offers can significantly reduce churn.

4. **Inactive members churning at 2x rate** — urgent
   re-engagement campaigns needed. Offer incentives
   for customers to activate additional products.

5. **Lost segment (75% churn)** — exit interviews needed
   to understand root cause and prevent further losses.

6. **Zero balance customers (36%)** — strong early churn
   signal. Flag these accounts for proactive retention
   before they officially close.

---

## 🎯 Skills Demonstrated
- Data cleaning and preprocessing with Pandas
- SQL querying and business segmentation with SQLite
- Exploratory data analysis and visualization
- RFM customer segmentation
- Interactive dashboard design with Power BI
- Business storytelling from raw data
- Version control with GitHub

---

## 👤 About
**Shiva Reddy Lekkala**
Aspiring Data Analyst | 2026 Fresher
- GitHub: [shivareddy-lekkala](https://github.com/shivareddy-lekkala)
