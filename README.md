# 🍽️ Restaurant User Rating Analysis — Zomato Dataset

An exploratory data analysis of Zomato restaurant data, examining how ratings are influenced by votes, cuisine variety, pricing, and locality — with restaurant distributions across cuisines, locations, and price ranges.

---

## 📌 Project Overview

This project uses Zomato's restaurant dataset to understand what factors affect a restaurant's aggregate rating. It explores the relationship between ratings and votes, cuisine count, average cost, and cuisine specificity — and also visualises how restaurants are distributed across cuisines, localities, and price ranges.

---

## 📂 Dataset

- **Source:** [Kaggle — Zomato Restaurants Dataset](https://www.kaggle.com/datasets/shrutimehta/zomato-restaurants-data)
- **File used:** `zomato_utf.csv`
- **Key columns:** `Restaurant Name`, `Cuisines`, `Aggregate rating`, `Votes`, `Average Cost for two`, `Locality`, `Price range`

---

## 🧹 Data Cleaning

- Checked and handled null values in the `Cuisines` column
- Imputed missing cuisine values with the **mode** (most frequent cuisine — North Indian)
- Confirmed no duplicate records in the dataset
- Converted `TotalCharges` to numeric where necessary

---

## 🔍 Analysis Breakdown

### ⭐ How Ratings Are Affected

| Feature | Inference |
|---|---|
| **Number of Votes** | Strong positive correlation — higher-rated restaurants receive significantly more votes. Most data concentrated between ratings 4 and 5 |
| **Number of Cuisines Served** | No significant impact — rating stays almost constant regardless of how many cuisines a restaurant offers |
| **Average Cost for Two** | No definite relationship — most orders fall below a certain cost threshold |
| **Cuisine Specificity** | Restaurants serving **niche/specific cuisines** (Peruvian, Latin American, Irish, Malwani) tend to have **higher ratings** |

### 🏷️ Restaurant Distribution

#### 🍛 By Cuisine
- Bar chart of top 17 cuisines by restaurant count
- **North Indian** cuisine is served by the most restaurants

#### 📍 By Locality
- Line chart of top 50 localities by restaurant count
- **Connaught Place** has the highest concentration of restaurants

#### 💰 By Price Range
- Bar chart of restaurant count across 4 price range tiers
- Majority of restaurants fall in **price range 1 or 2** (budget-friendly)

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Core language |
| Pandas | Data loading, cleaning & manipulation |
| NumPy | Numerical operations |
| Matplotlib | Bar charts & scatter plots |
| Seaborn | Scatter plots, bar plots & line plots |
| Google Colab | Development environment |

---

## 🚀 How to Run

### Option 1 — Open in Google Colab
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

*(Replace with your actual Colab notebook link)*

### Option 2 — Run Locally
```bash
git clone https://github.com/anshu1516/Restaurant-Rating-Analysis.git
cd Restaurant-Rating-Analysis

pip install pandas numpy matplotlib seaborn

jupyter notebook User_Rating_of_a_restaurant_case_study.ipynb
```

> **Note:** Download `zomato_utf.csv` from Kaggle and place it in the same directory before running.

---

## 💡 Key Insights

- ⭐ **Votes are the strongest indicator** of a restaurant's aggregate rating
- 🍽️ Serving **more cuisines doesn't improve ratings** — quality over quantity matters
- 🎯 **Niche cuisine restaurants** (Peruvian, Irish, Malwani) tend to be rated higher
- 📍 **Connaught Place** is the most restaurant-dense locality in the dataset
- 💸 Most restaurants are **budget to mid-range** (price range 1–2)

---

## 👤 Author

**Anshu** — [GitHub](https://github.com/anshu1516)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
