# Customer Churn Prediction Project

## What This Does
Basically, this is a machine learning project I did to predict which customers a telecom company might lose. I used a dataset with a bunch of customer info to train a model that figures out who's likely to leave. The goal is to give the company a heads-up so they can try to keep those customers.

---

## How I Did It
I went with a **Logistic Regression** model because it's a solid choice for a binary classification problem like this (customer stays or customer leaves). Here's the pipeline:

1.  **Data Loading**: I grabbed the `Telco-Customer-Churn.csv` dataset. The `customerID` column was useless for the model, so I dropped it.
2.  **Preprocessing**:
    * The `TotalCharges` column was a mess, with some non-numeric values. I fixed that by converting it to numbers and filling the missing spots with the median.
    * I used `LabelEncoder` to convert all the other object-type columns into numbers so the model could actually work with them.
3.  **Scaling**: The numbers were all over the place, so I used `StandardScaler` to normalize them. This helps the Logistic Regression model converge faster and perform better.
4.  **Training**: Split the data into a training set and a testing set (80/20 split), and then trained the model.
5.  **Evaluation**: I checked how well the model did using accuracy, precision, and recall.

---

## My Results
The model's performance on the test data was:

* **Accuracy**: 0.815
* **Precision**: 0.677
* **Recall**: 0.579

I also looked at the feature coefficients to see what was most important for the model's predictions. The top 5 features were:

| Feature | Coefficient |
| :--- | :--- |
| tenure | -1.316812 |
| MonthlyCharges | -0.671707 |
| Contract | -0.605530 |
| TotalCharges | 0.599436 |
| PhoneService | -0.309064 |

---

## Wanna Run It Yourself?
You can clone the repo and run the Jupyter Notebook. It's pretty straightforward.

1.  **Clone the repository**:
    ```bash
    git clone [https://github.com/syedaaniba/Customer-churn-prediction_.git](https://github.com/syedaaniba/Customer-churn-prediction_.git)
    ```
2.  **Go into the project folder**:
    ```bash
    cd Customer-churn-prediction_
    ```
3.  **Install the libraries**: Make sure you have pandas and scikit-learn installed. If not, just run:
    ```bash
    pip install pandas scikit-learn
    ```
4.  **Launch the notebook**:
    ```bash
    jupyter notebook customer_churn_predictor.ipynb
    ```
