# 🔍 Exploratory Analysis Report – Iris Dataset (Team Project)

## 📝 Project Overview

This collaboration aimed to perform an in-depth statistical and graphical analysis of the iconic `iris` dataset, which features three flower species: **Setosa**, **Versicolor**, and **Virginica**.

---

## 👥 Team Roles

- Each team member focused on **one species**:
  - Setosa
  - Versicolor
  - Virginica

- The individual analyses were later **merged** into a global synthesis, highlighting morphological patterns that distinguish the species.

---

## ⚙️ Methodology

- Leveraged Python data manipulation libraries and visualization tools.
- Initial focus on each individual species, with:
  - Calculation of **means**, **medians**, **standard deviations**
  - Analysis of **variable distributions** (histograms, density curves)
  - **Correlation heatmaps** for numeric features
  - **Cross-species pattern analysis** (scatter plots, ggpairs-style matrix)

---

## 📊 Visualizations

- **Histograms** per species to explore distribution shapes.
- **Overlaid density curves** for side-by-side variable comparisons.
- **Correlation matrices (heatmaps)** for each species.
- **Scatter plots** to visualize species separability.
- **ggpairs-like plots** showing multi-variable relationships across all species.

---

## 🔎 Key Insights

- **Setosa** is **clearly separated** from the other species, with significantly smaller petals.
- **Versicolor** has **intermediate petal sizes** and shows strong correlation between `Petal.Length` and `Petal.Width`.
- **Virginica** displays **larger petal values**, sometimes overlapping with Versicolor.
- **Petal features** are more discriminating for species classification than sepal measurements.
- The heatmap reveals **stable structural correlations** (especially between Petal.Length and Petal.Width) within each species.

---

## 🧠 Conclusion

This group analysis delivered a **detailed, comparative understanding** of all three iris species.  
Statistical visualizations (histograms, heatmaps, ggpairs) highlighted:
- The most **discriminant variables**
- **Morphological patterns** unique to each species
- The clear potential for building a **supervised classification model** in further work
