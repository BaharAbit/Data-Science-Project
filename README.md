# 🎵 Spotify Data Science Project: Exploring Track Popularity & Audio Attributes

This repository contains the comprehensive Data Science and Analytics project developed for the **CS210 - Introduction to Data Science** course. The project analyzes a rich Spotify dataset to uncover what makes a song popular, tests key musical hypotheses, and applies Machine Learning to predict song popularity.

---

## 📊 1. Core Research Questions & Hypotheses
The project scientifically tests the following claims using statistical methods:
* **Hypothesis 1:** High energy songs exhibit higher popularity scores due to modern streaming trends.
* **Hypothesis 2:** Explicit tracks achieve a statistically significant difference in popularity compared to non-explicit tracks.
* **Hypothesis 3:** Acousticness and loudness have a strong correlation that influences track placement in major playlists.

---

## 🛠️ 2. Project Workflow & Notebook Structure

### 🔹 Data Preprocessing & Cleaning
* Handled missing values and standardized data types across thousands of Spotify tracks.
* Dropped unnecessary columns and filtered out anomalies to ensure statistical accuracy.

### 🔹 Exploratory Data Analysis (EDA) & Visualization
* **Feature Distributions:** Distribution analysis of core audio features (`danceability`, `energy`, `loudness`, `acousticness`, `liveness`).
* **Correlation Matrix:** A detailed correlation heatmap demonstrating the inner relationships between musical metrics (e.g., how loudness relates to energy).
* **Exploriteness vs. Popularity:** Categorical visualizations breaking down how explicit content impacts modern streaming metrics.

### 🔹 Machine Learning & Predictive Modeling
* Implemented regression/classification pipelines using **Scikit-learn**.
* Scaled audio features and split data into training/testing sets to predict the `popularity` metric.
* Evaluated model performance using data-driven benchmarks.

---

## 🚀 3. How to View the Project Interactively
> ⚠️ **Note:** GitHub's built-in notebook viewer frequently fails to render heavy Jupyter outputs and widgets (resulting in the *Invalid Notebook* error). 

To view the complete notebook with all code cells, markdown documentations, and beautiful Seaborn/Matplotlib charts fully rendered, please use the interactive link below:

👉 **[Click Here to Open the Full Project via NBViewer](https://nbviewer.org/github/BaharAbit/Data-Science-Project/blob/main/CS_210_Project%20%282%29.ipynb)**

---

## 💻 4. Technical Stack & Libraries
* **Language:** Python
* **Data Libraries:** Pandas, NumPy
* **Statistical Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-learn
* **Environment:** Jupyter Notebook / Google Colab
