# 🚗 Car Price Prediction using Machine Learning

A Machine Learning project that predicts the **selling price of used cars** based on various features such as manufacturing year, present price, kilometers driven, fuel type, seller type, transmission, and owner history.

This project demonstrates the complete machine learning workflow, including data preprocessing, feature encoding, model training, evaluation, and comparison of regression algorithms.

---

# 📌 Project Objective

The objective of this project is to build a regression model that can accurately estimate the selling price of a used car using historical car data.

---

# 🚀 Features

* Load and analyze the dataset
* Data preprocessing and feature encoding
* Train-test data splitting
* Train Linear Regression model
* Train Lasso Regression model
* Evaluate models using R² Score
* Visualize Actual vs Predicted Prices
* Compare the performance of different regression models

---

# 🛠 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

# 📂 Project Structure

```text
Car_Price_Prediction/
│
├── car data.csv
├── Car_Price_Prediction.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

# 📊 Dataset Features

The dataset contains the following features:

| Feature       | Description               |
| ------------- | ------------------------- |
| Car_Name      | Name of the car           |
| Year          | Manufacturing year        |
| Present_Price | Current showroom price    |
| Kms_Driven    | Total kilometers driven   |
| Fuel_Type     | Petrol / Diesel / CNG     |
| Seller_Type   | Dealer or Individual      |
| Transmission  | Manual or Automatic       |
| Owner         | Number of previous owners |
| Selling_Price | Target variable           |

---

# 🔄 Data Preprocessing

The following preprocessing steps were performed:

* Loaded the dataset using Pandas
* Checked dataset information and summary statistics
* Encoded categorical variables into numerical values
* Removed the `Car_Name` column
* Selected features and target variable
* Split the dataset into training and testing sets

---

# 🤖 Machine Learning Models

Two regression algorithms were trained and compared:

* Linear Regression
* Lasso Regression

---

# 📈 Model Performance

| Model             | Training R² Score | Testing R² Score |
| ----------------- | ----------------: | ---------------: |
| Linear Regression |        **0.8850** |       **0.7979** |
| Lasso Regression  |        **0.8470** |       **0.7946** |

**Best Performing Model:** Linear Regression

---

# 📉 Evaluation Metric

The models were evaluated using the **R² Score**, which measures how well the predicted values fit the actual selling prices.

---

# 📊 Visualizations

The project includes:

* Scatter Plot of Actual vs Predicted Prices (Training Data)
* Scatter Plot of Actual vs Predicted Prices (Testing Data)

These visualizations help assess how closely the predicted prices match the actual values.

---

# ▶️ How to Run

1. Clone the repository.

```bash
git clone <repository-url>
```

2. Navigate to the project directory.

```bash
cd Car_Price_Prediction
```

3. Install the required libraries.

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook and run all cells.

---

# 📚 Concepts Practiced

This project demonstrates:

* Exploratory Data Analysis (EDA)
* Data Preprocessing
* Feature Encoding
* Regression Analysis
* Model Training
* Model Evaluation
* Model Comparison
* Data Visualization

---

# 💡 Future Improvements

* Perform feature engineering (e.g., calculate car age from manufacturing year)
* Hyperparameter tuning for Lasso Regression
* Compare additional regression models such as Ridge Regression, Decision Tree Regressor, and Random Forest Regressor
* Save the trained model using Joblib
* Build a web application using Flask or Streamlit for real-time car price prediction

---

# 🎯 Learning Outcome

This project strengthened my understanding of regression algorithms and the end-to-end machine learning workflow. It provided practical experience in preprocessing data, training multiple models, evaluating their performance, and interpreting regression results through visualization.

---

# 👨‍💻 Author

**B. Ibrahim**

Computer Science Graduate

Aspiring Machine Learning Engineer
