# 🏠 California Housing Price Prediction

A complete machine learning pipeline for predicting median house values in California using the famous California Housing dataset.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23FF6F00.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)

## 📋 Overview

This project implements a full ML workflow:
- Stratified train-test split based on income categories
- Robust data preprocessing pipeline
- Training and evaluation of multiple regression models
- Cross-validation for reliable performance estimation

## ✨ Features

- Stratified sampling to maintain income distribution
- Automated preprocessing pipeline using `ColumnTransformer`
- Comparison of **Linear Regression**, **Decision Tree**, and **Random Forest**
- Proper cross-validation evaluation
- Clean and reproducible code

## 📊 Dataset

- **California Housing Dataset** (`housing.csv`)
- Target: `median_house_value`
- Features include: housing median age, total rooms, total bedrooms, population, households, median income, and ocean proximity.

## 🛠 Technologies Used

- **Python** 3
- **pandas** & **numpy**
- **scikit-learn** (Pipelines, ColumnTransformer, models & evaluation)

## 🚀 Installation

```bash
git clone https://github.com/yourusername/house-price-prediction.git
cd house-price-prediction

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate          # Linux/Mac
# venv\Scripts\activate           # Windows

pip install -r requirements.txt

📁 Project Structure
Bashhouse-price-prediction/
├── housing.csv
├── main.py                 # Main script
├── requirements.txt
├── README.md
└── notebooks/              # (Optional) Jupyter notebooks for EDA

💻 How to Run
Bashpython main.py
The script will:

Load the dataset
Perform stratified train-test split
Build and apply the preprocessing pipeline
Train Linear Regression, Decision Tree, and Random Forest models
Display cross-validation RMSE statistics for each model

📈 Model Performance
Random Forest usually performs the best among the three models.
🔧 Code Highlights

StratifiedShuffleSplit based on income categories
ColumnTransformer + Pipeline for numerical & categorical features
Median imputation + Standard Scaling for numerical features
One-Hot Encoding for ocean_proximity
10-fold cross-validation for robust evaluation

📌 Future Improvements

Hyperparameter tuning using GridSearchCV or RandomizedSearchCV
Advanced models (XGBoost, LightGBM, CatBoost)
Better feature engineering (rooms per household, etc.)
Model interpretability with SHAP values
Build a web app using Streamlit

🤝 Contributing
Contributions, issues, and feature requests are welcome!
📄 License
This project is licensed under the MIT License.

Made with ❤️ using scikit-learn
text---

5. **Scroll down and click "Commit changes"**
   - Add a commit message like: `Update README.md with improved content`
   - Click **Commit changes**

---

Done! Your README should now look clean and professional.

Would you like me to also help you update your `main.py` file to make it cleaner and better organized?
