# ✈️ **Feature Engineering — Flight Price Prediction Masterclass** ✈️

<p align="center">
  <img src="https://media.giphy.com/media/26AHON5s1sF4jyX4A/giphy.gif" alt="Airplane taking off" width="600"/>
</p>

<p align="center">
  <b>🛩️ <i>From Raw Data → Runway-Ready Features</i> 🛩️</b>
</p>

---

## 🗺️ **Flight Plan Overview**

Welcome aboard! This project is a comprehensive **Feature Engineering** lab built around real-world **airline flight ticket data**. Just like a pilot needs a clear flight plan before takeoff, a Machine Learning model needs well-engineered features before it can soar.

In this repository, we take an **airlines dataset** (flights between March–June 2019 across Indian cities) and transform it from a cluttered boarding gate into a precision-engineered machine-learning-ready dataset.

<p align="center">
  <img src="https://img.shields.io/badge/Purpose-ML%20Feature%20Engineering-blue?style=flat-square&logo=apache-airflow" alt="Purpose Badge"/>
  <img src="https://img.shields.io/badge/Dataset-Airlines%20Price%20Prediction-orange?style=flat-square" alt="Dataset Badge"/>
  <img src="https://img.shields.io/badge/Tools-Pandas%20%7C%20Scikit--learn%20%7C%20Seaborn-green?style=flat-square" alt="Tools Badge"/>
  <img src="https://img.shields.io/badge/Status-✅%20Completed-brightgreen?style=flat-square" alt="Status Badge"/>
</p>

---

## 🛫 **What This Project Does**

This lab takes you on a full **Feature Engineering journey** — the single most impactful step in any successful ML pipeline. We start with a raw spreadsheet of flight data and systematically prepare it for predictive modeling.

### 🎯 **The Core Mission**

> **Transform raw airline ticket data into a high-quality feature set suitable for flight price prediction using the three pillars of Feature Engineering: Transformation → Selection → Extraction.**

### 📊 **Dataset at a Glance**

| Aspect | Detail |
|--------|--------|
| 🗓️ **Time Period** | March – June 2019 |
| 🌏 **Routes** | Indian cities (Bangalore, Chennai, Delhi, Kolkata, Mumbai, Cochin, Hyderabad, New Delhi) |
| ✈️ **Airlines** | Air Asia, Air India, GoAir, IndiGo, Jet Airways, SpiceJet, Trujet, Vistara, Multiple carriers |
| 📏 **Original Features** | 11 columns |
| 🔢 **After Engineering** | 38+ columns |
| 🎯 **Target Variable** | `Price` (flight ticket price) |

---

## 🛬 **The Runway: Feature Engineering Pipeline**

<p align="center">
  <b>🛫 Raw Data → 🏗️ Transformation → 🎯 Selection → 🔬 Extraction → 🛬 ML-Ready</b>
</p>

---

### 🏗️ **1. Feature Transformation — "Preparing for Takeoff"**

> *Turning categorical mess into numerical gold.*

#### 🔤 **One-Hot Encoding** *(Categorical → Binary Columns)*
- **Airline** — Each airline becomes its own binary column
- **Source** — Each departure city becomes a binary column  
- **Destination** — Each arrival city becomes a binary column
- **Result:** 11 original features → **38 engineered features** 🚀

#### 🏷️ **Label Encoding** *(Ordinal Mapping)*
- `Total_Stops` mapped: `"non-stop" → 0`, `"1 stop" → 1`, ..., `"4 stops" → 4`

#### ⏰ **Date/Time Engineering** *(Temporal Wizardry)*

| Original | Transformed Features |
|----------|---------------------|
| `Duration` | ➜ `Duration_hours`, `Duration_minutes`, `Duration_Total_mins` |
| `Dep_Time` | ➜ `Dep_Hour`, `Dep_Min`, `dep_timezone` (Night/Morning/Afternoon/Evening) |
| `Arrival_Time` | ➜ `Arrival_Hour`, `Arrival_Min`, `arr_timezone` |
| `Date_of_Journey` | ➜ `Month`, `Day`, `Year`, `day_of_week` |

<p align="center">
  <img src="https://img.shields.io/badge/🕐-60%20minutes%20in%20Duration_Total_mins-blueviolet?style=flat-square" alt="Duration"/>
  <img src="https://img.shields.io/badge/🌙-Night%20Timezone%20Created-9cf?style=flat-square" alt="Timezone"/>
</p>

---

### 🎯 **2. Feature Selection — "Choosing Your Gate"**

> *Identifying which features matter most for price prediction.*

We use **correlation analysis** to find the strongest relationships with the target variable (`Price`):

- 🔥 **Heatmap** (Seaborn) — Visual correlation matrix (Red-Yellow-Green spectrum)
- 📊 **Correlation bar chart** — Ranked feature importance
- ✅ **Top correlated features** identified for regression modeling

<p align="center">
  <code>⚡ Highly Correlated → Strong Price Predictors</code><br/>
  <code>🧊 Low Correlation → Safe to Drop</code>
</p>

---

### 🔬 **3. Feature Extraction — "Turbulence to Smooth Flight (PCA)"**

> *Dimensionality reduction: combining features for cleaner signals.*

**Principal Component Analysis (PCA)** is applied to reduce the feature space while preserving variance:

| Component | Explained Variance |
|-----------|------------------|
| PC1 | 17.54% |
| PC2 | 12.11% |
| **16 components** | **95% variance preserved** |
| Cumulative curve | 📈 *Elbow method for optimal component count* |

<p align="center">
  <b>🎯 Rule of Thumb:</b> Choose components until 95% variance is explained
</p>

---

## 🧰 **Tools Used in the Cockpit**

| Tool | Purpose |
|------|---------|
| <img src="https://img.shields.io/badge/-Pandas-150458?logo=pandas&logoColor=white" alt="Pandas"/> | Data manipulation, `get_dummies()`, datetime extraction |
| <img src="https://img.shields.io/badge/-NumPy-013243?logo=numpy&logoColor=white" alt="NumPy"/> | Array operations, `np.where()` for category merging |
| <img src="https://img.shields.io/badge/-Seaborn-3776AB?logo=python&logoColor=white" alt="Seaborn"/> | Correlation heatmaps with `RdYlGn` colormap |
| <img src="https://img.shields.io/badge/-Matplotlib-11557C?logo=python&logoColor=white" alt="Matplotlib"/> | Bar charts & visualization customization |
| <img src="https://img.shields.io/badge/-Plotly-3F4F75?logo=plotly&logoColor=white" alt="Plotly"/> | Interactive PCA explained variance area chart |
| <img src="https://img.shields.io/badge/-Scikit--learn-F7931E?logo=scikit-learn&logoColor=white" alt="Scikit-learn"/> | `StandardScaler`, `PCA`, `OneHotEncoder` |

---

## 🧪 **What I Learned** 🧠

> *"A model is only as good as its features."*

### 🌟 **Core Takeaways**

1. 🔄 **Feature Transformation is non-negotiable** — Raw categorical data is useless to ML algorithms. One-hot encoding, label encoding, and datetime parsing are the gateways to usable data.

2. 📐 **Domain-specific engineering matters** — Extracting hours, minutes, timezones, and weekdays from timestamps captures real-world patterns (e.g., morning flights vs. red-eye flights have different pricing).

3. 🎯 **Feature Selection prevents noise** — Not all features are equal. Correlation analysis (heatmaps + bar charts) lets you separate signal from noise, reducing overfitting risk.

4. 🧩 **PCA is a powerful dimensionality reduction tool** — By projecting high-dimensional data onto principal components, we preserve 95% of variance with only 16 features instead of 26. This speeds up training and reduces the curse of dimensionality.

5. 💡 **The elbow method works** — Visualizing cumulative explained variance helps you pick the optimal number of PCA components intuitively.

6. 📊 **Visualization accelerates insight** — A well-designed heatmap or bar chart reveals relationships that raw numbers hide.

---

## 🚀 **How to Run This Project**

```bash
# 1. Clone the repository
git clone https://github.com/your-username/feature-engineering-airlines.git
cd feature-engineering-airlines

# 2. Install dependencies
pip install pandas numpy seaborn matplotlib scikit-learn plotly openpyxl

# 3. Launch the notebook
jupyter notebook Feature_Engineering_Lab.ipynb
```

> **Note:** The notebook automatically downloads `airlines_data.xlsx` from IBM Cloud. If offline, place the file in the project root directory.

---

## 📁 **Project Structure**

```
📦 Feature Engineering — ML Coursera
├── 📄 Feature_Engineering_Lab.ipynb  ← Main lab notebook
├── 📊 airlines_data.xlsx             ← Raw flight ticket dataset
└── 📝 README.md                      ← You are here 🛩️
```

---

## 🎓 **Acknowledgments**

- **IBM Skills Network** — For providing the airlines dataset and lab framework
- **Svitlana Kramar** — Original lab author and instructor
- **Coursera** — Feature Engineering course platform

---

<p align="center">
  <img src="https://media.giphy.com/media/l0HlNQ03J5JxX6lva/giphy.gif" alt="Airplane landing" width="400"/>
</p>

<p align="center">
  <b><i>🛬 Smooth landing. Features ready for takeoff. 🛫</i></b>
</p>

<p align="center">
  <sub>Made with ❤️, ☕ coffee, and a passion for ML.</sub>
</p>