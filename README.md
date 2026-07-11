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
