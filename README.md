# Credit Card Fraud Detection

![Project summary](fraud_detection_summary.png)

## What this project does

This project tries to spot fraud in credit card transactions.

The tricky part is that fraud is very rare. Out of **284,807 transactions, only 492 are fraud**. That's less than 1 in 500.

## My first try

My first model showed **93% accuracy**, so I thought it was great.

When I tested it on real-world data, it had a big problem:
- It caught most frauds
- But it also wrongly flagged **2,521 normal transactions** as fraud

Only **3 out of 100** of its alerts were actual fraud.

**What I learned:** accuracy can be misleading when fraud is this rare. A model that says "no fraud" every time would still get 99.8% accuracy.

## How I improved it

- Tested on data that looks like real life (mostly normal transactions)
- Checked **how many frauds were caught** and **how many alerts were correct**, not only accuracy
- Used all the data instead of throwing most of it away
- Cleaned the data (removed duplicates, scaled values)
- Tried 3 models: Logistic Regression, Random Forest and XGBoost

## Results

| Model | Frauds caught (out of 95) | Wrong alerts |
|---|---|---|
| My first try | 85 | 2,521 |
| Logistic Regression | 70 | 9 |
| Random Forest | 73 | 10 |
| **XGBoost (best)** | **71** | **1** |

**XGBoost worked best.** It catches about 3 out of 4 frauds, and only 1 of its alerts was wrong.

If you want to catch more frauds, you can make the model more sensitive. For example, it can catch 76 frauds with 20 wrong alerts.

## What I'd do next

- Test the model on newer transactions than the ones it learned from
- Explain why each transaction was flagged

## How to run it

1. Download `creditcard.csv` from [Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
2. Run `pip install pandas numpy scikit-learn xgboost matplotlib`
3. Open `Creditcard.ipynb` and run all cells

**Tools used:** Python, pandas, scikit-learn, XGBoost, matplotlib
