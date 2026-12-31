# Employee Burnout Analysis

Burnout usually gets noticed late, often when someone is already struggling or about to leave. In this project I tried to predict an employee's **Burn Rate** (0 to 1) from basic work data, and to see which factors are most closely linked with it.

I did this as a student project for TIRTC, December 2026.

## Data

22,750 employee records with 9 columns: joining date, gender, company type, WFH setup, designation, resource allocation, mental fatigue score and burn rate (the target).

Three columns had missing values. I dropped the rows with no burn rate, since filling in the target would mean training on made-up answers. Missing feature values were filled with the median, learned from the training data only.

## What I did

1. Cleaned the data and turned joining date into tenure in days
2. Explored it with charts
3. Split into train and test sets before any imputing or scaling
4. Compared a mean baseline, Linear Regression, Ridge, Random Forest and Hist Gradient Boosting using 5-fold cross-validation
5. Tuned the best model and tested it once on the held-out data

## Results

Tuned Hist Gradient Boosting, on the test set:

| MAE | RMSE | R² |
|---|---|---|
| 0.046 | 0.059 | 0.91 |

Mental fatigue score matters most by a wide margin, followed by resource allocation and designation. People with a WFH setup also had lower burn rates on average (about 0.40 against 0.52).

Tuning barely changed anything (cross-validation RMSE went from 0.0597 to 0.0595), so the default settings were already close.

## Things to keep in mind

- The score is high mainly because mental fatigue is very strongly correlated with burn rate (0.94). When that score is missing, the average error roughly doubles.
- These are associations, not proof that any factor causes burnout.
- Predictions like this should only be used to support people, never to rank or punish them.

## What an organisation could do

- Offer short, voluntary and confidential fatigue check-ins
- Review workloads before assigning more to people who are already stretched
- Give senior roles more support, such as delegation and protected time off
- Offer WFH or flexible options where possible, and check whether it helps

## Running it

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl notebook
jupyter notebook Employee_Burnout_Analysis.ipynb
```

Keep `2_Dataset_Workforce_Wellness_Analytics.xlsx` in the same folder as the notebook.

## Author

Lokesh J
B.Tech AI & ML, Panimalar Engineering College
[github.com/LOKESH055](https://github.com/LOKESH055)
