Sales Prediction using Machine Learning
Predict sales based on TV, Radio, and Newspaper advertising spend.

Files

sales_prediction.py — ML pipeline
Advertising.csv — Dataset (200 rows)


How to Run
bashpip install pandas numpy scikit-learn matplotlib seaborn 
python sales_prediction.py

Models Used

Linear Regression
Ridge Regression
Lasso Regression ⭐ Best (R² = 0.9919)
Random Forest
Gradient Boosting


Key Findings

TV is the strongest sales driver (r = 0.782)
TV × Radio together boost sales more than either alone
Newspaper has almost zero impact — budget better spent on TV/Radio
Best budget mix: TV = $250K, Radio = $45K, Newspaper = $5K


Tech Stack
Python, Scikit-learn, Pandas, NumPy