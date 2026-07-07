# Customer Shopping Behavior — Exploratory Data Analysis

A classic **data analytics EDA project** (Jupyter Notebook) analysing a retail
**customer shopping behaviour** dataset of 3,900 transactions. This is the Python
EDA companion to the original **SQL + Power BI** project — same data, analysed and
visualised with pandas, matplotlib and seaborn.

## 📓 What's inside

```
customer-behavior-eda/
├─ Customer_Shopping_Behavior_EDA.ipynb   # the main notebook (run this)
├─ data/
│   ├─ customer_shopping_behavior.csv     # the dataset (3,900 rows)
│   └─ original_sql_queries.sql           # the SQL from the original project
├─ requirements.txt
└─ README.md
```

## 🔎 What it covers

A standard end-to-end analysis workflow:

1. **Business understanding** — the questions we want to answer
2. **Data loading** — read the dataset
3. **Data inspection** — structure, dtypes, summary stats, missing values, duplicates
4. **Data cleaning & preparation** — tidy column names, fill missing review
   ratings, convert Yes/No flags to booleans, engineer an Age Group column
5. **Exploratory Data Analysis**
   - Customer Demographics (age, gender, age groups)
   - Purchase Behaviour (amount distribution, by category, by season)
   - Product Analysis (top items, sizes, colours)
   - Loyalty, Subscriptions & Promotions (subscription impact, frequency,
     discounts, review ratings)
   - Payment & Shipping preferences
   - Correlation heatmap of numeric features
6. **Key insights** (computed from the data)
7. **Conclusion & recommendations**
8. **Future work**

Charts use **matplotlib** and **seaborn**: histogram, bar, barh, pie, box plot
and heatmap.

## ⚙️ How to run

```bash
cd customer-behavior-eda
pip install -r requirements.txt
jupyter notebook Customer_Shopping_Behavior_EDA.ipynb
```

Then in Jupyter: **Kernel → Restart & Run All** to execute every cell top to
bottom. (Also works in VS Code with the Jupyter extension, or in Google Colab —
just upload the `data/` folder too.)

## 🛠 Tech stack

Python · pandas · numpy · matplotlib · seaborn · Jupyter

## 📊 Example insights produced

- Total revenue and average purchase amount across all customers
- Top product category and most-purchased item
- Gender split and largest age group
- Subscription rate and share of discounted purchases
- Most popular payment method and average review rating
