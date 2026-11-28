**Bank Marketing: Term Deposit Subscription Prediction**
A machine learning project that predicts whether a bank customer will subscribe to a term deposit, using a Decision Tree classifier.

**Problem**
Banks run phone campaigns to sell term deposits, but only a small share of customers say yes. A model that predicts who is likely to subscribe can help the bank decide whom to focus on.

**Dataset**
Source: UCI Bank Marketing dataset (bank-full.csv)
Size: 45,000+ customer records
Target: y (subscribed to a term deposit: yes / no)
Features: age, job, marital status, education, balance, loans, contact type, month, previous campaign outcome and more

**What I did**
Loaded the data, checked for missing values and removed duplicate records.
Converted categorical columns into numeric form using one-hot encoding.
Looked at the target variable and how many customers subscribed.
Split the data into 80% training and 20% testing sets using stratified sampling.
Built a Decision Tree classifier (entropy criterion, max_depth=6, min_samples_leaf=20).
Printed the tree rules, and calculated entropy and information gain for each split.
Visualized the decision tree.
Evaluated the model with accuracy, a confusion matrix and a classification report.
Found the top factors influencing subscription using feature importance.

**Results**
Accuracy: 89.82%
Precision / Recall for "yes": 0.62 / 0.33 


**Limitations and future work**
Only about 12% of customers subscribe, so accuracy alone can be misleading; precision and recall for the "yes" class matter too.
The duration column (call length) is only known after a call ends, so a future version could remove it to make the model more realistic.
Future work: compare with other models such as Logistic Regression and Random Forest.
