# 🍔 Food Pandas Project

A data analysis and predictive modeling project built using **Python, Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn** to analyze food delivery operations and identify delivery failure risks.

---

## 📌 Project Overview

This project focuses on analyzing food delivery data to improve operational efficiency by:

- Cleaning raw delivery datasets
- Detecting outliers in weather conditions
- Engineering useful delivery features
- Building machine learning models
- Predicting delayed deliveries
- Visualizing business insights

The goal is to reduce:

- Delivery delays
- SLA penalties
- Customer dissatisfaction
- Operational inefficiencies

---

## 📂 Dataset

The dataset contains information such as:

- Delivery date
- Distance traveled
- Weather conditions
- Temperature
- Wind speed
- Delivery time
- Vehicle details
- Delay status

### Target Variable
```python
delay_flag = 1  # Delayed Delivery
delay_flag = 0  # On-time Delivery
