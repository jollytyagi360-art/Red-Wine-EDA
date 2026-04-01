# 🍷 Red Wine Quality Analysis (EDA Project)

## 📊 Business Problem

A wine company wants to understand the key factors affecting the quality of red wine.
The objective is to identify important chemical properties that influence wine quality so that production can be optimized and customer satisfaction improved.

---

## 🎯 Objective

To perform exploratory data analysis (EDA) on the Red Wine dataset and extract meaningful insights that can help improve wine quality.

---

## 🔍 Approach

* Loaded dataset using Pandas
* Performed data cleaning and removed duplicates
* Conducted exploratory data analysis (EDA)
* Used Matplotlib and Seaborn for visualization
* Created a new feature (Good vs Bad wine classification)

---

## 📊 Visualizations & Insights

### 🔥 Correlation Heatmap

![Heatmap](Screenshot%202026-04-01%20225805.png)

**Insight:**

* Alcohol shows the strongest positive relationship with wine quality
* Volatile acidity negatively impacts wine quality
* Some features show weak correlation, indicating limited influence

---

### 📊 Quality Distribution

![Quality](Screenshot%202026-04-01%20225952.png)

**Insight:**

* Most wines fall within the quality range of 5–6
* The dataset is skewed toward average-quality wines

---

### 🍷 Alcohol vs Quality

![Alcohol](Screenshot%202026-04-01%20230103.png)

**Insight:**

* Wines with higher alcohol content tend to have better quality ratings
* Alcohol is a key factor influencing wine quality

---

### ⚠️ Volatile Acidity vs Quality

![Acidity](Screenshot%202026-04-01%20230233.png)

**Insight:**

* Higher volatile acidity is associated with lower wine quality
* Controlling acidity is crucial for improving taste

---

### ✅ Good vs Bad Wine Comparison

![Good vs Bad](Screenshot%202026-04-01%20230312.png)

**Insight:**

* Good quality wines have significantly higher alcohol levels compared to bad quality wines
* Clear separation between categories validates feature importance

---

## 💡 Key Insights

* Most wines fall in the quality range of 5–6
* Alcohol positively affects wine quality
* Volatile acidity negatively affects quality
* Higher alcohol wines tend to be better

---

## 📈 Business Recommendations

* Optimize alcohol levels within safe production limits
* Reduce volatile acidity during fermentation
* Focus on improving mid-range quality wines (5–6 range)

---

## 🛠 Tools Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
