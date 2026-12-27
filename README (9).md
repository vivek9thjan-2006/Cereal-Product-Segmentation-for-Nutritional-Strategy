# 🥣 Cereal Product Segmentation for Nutritional Strategy

### 👥 Team: Neural Nexus
1. **Ranit Ghosh**
2. **Rittik Das**
3. **Soumyadeep Das**
4. **Vivek Majumder**

---

## 📌 Project Overview
This unsupervised machine learning project groups breakfast cereals into market segments based on their nutritional composition. It applies three clustering approaches: **K-Means** (partitional), **Agglomerative** (hierarchical) and **DBSCAN** (density-based). The results support product positioning and the search for under-served niches.

```mermaid
flowchart LR
    A[cereal.csv] --> B[Cleaning]
    B --> C[Standardisation]
    C --> D[K-Means]
    C --> E[Ward hierarchical]
    C --> F[DBSCAN]
    D --> G[Segment profiles]
    E --> G
    F --> H[Atypical products]
    G --> I[Business recommendations]
    H --> I
```

---

## 🗂️ Dataset
`cereal.csv`: 74 cereals, 7 columns.

- **Identifiers:** `Cereal Name`, `Manufacturer`
- **Clustering features:** `Calories`, `Protein (g)`, `Fat`, `Sugars`, `Vitamins and Minerals`

> **Note on units:** the project brief describes the values as per 100 g, but their size (50 to 160 kcal) suggests they are per serving. No serving weight is provided, so values are used as given.

---

## 📂 Project Structure

```
Cereal-Product-Segmentation/
│
├── KMeans_Clustering.ipynb
├── Hierarchical_Clustering.ipynb
├── DBSCAN_Clustering.ipynb
├── cereal.csv
├── .gitignore
├── requirements.txt
└── README.md
```

---

## ⚙️ Environment Setup & Execution

```powershell
# 1. Create the virtual environment
python -m venv .venv

# 2. Activate it (Windows PowerShell)
.\.venv\Scripts\Activate.ps1

# 3. Upgrade packaging tools
python -m pip install --upgrade pip setuptools wheel

# 4. Install project dependencies
python -m pip install -r requirements.txt

# 5. Start Jupyter, open each notebook and run all cells
jupyter notebook
```

On macOS or Linux, activate with `source .venv/bin/activate`.

The notebooks are independent. A suggested reading order is K-Means, Hierarchical, then DBSCAN.

---

## 🔬 Method
- The invalid value `Sugars = -1` (Quaker Oatmeal) is replaced by the median, 6.
- The five features are standardised to z-scores.
- PCA is used only for plotting; two components show 62.7% of the variance.
- K-Means: elbow and silhouette analysis, k = 6.
- Hierarchical: Ward, complete and average linkage compared, Ward with 6 clusters chosen.
- DBSCAN: k-distance graph and parameter grid, `eps = 1.5`, `min_samples = 4`.

---

## 📊 Key Results

| Method | Clusters | Silhouette | Notes |
|--------|----------|------------|-------|
| K-Means | 6 | 0.342 | Used for the main segments |
| Hierarchical (Ward) | 6 | 0.291 | Adjusted Rand Index of 0.65 with K-Means |
| DBSCAN | 2 + noise | 0.443 | Score excludes 11 noise products, so it is not directly comparable |

### K-Means Segments

| Segment | Products | Representative product |
|---------|----------|------------------------|
| Sweet / kids | 22 | Lucky Charms |
| Low-sugar everyday | 22 | Corn Flakes |
| Energy-dense | 12 | Basic 4 |
| High-protein | 8 | Quaker Oat Squares |
| Super-fortified | 6 | Just Right Crunchy Nuggets |
| Ultra-light | 4 | Puffed Wheat |

The representative product is the real cereal closest to the cluster centroid.

---

## 💡 Business Recommendations
1. **High-protein sweet cereal:** no product combines at least 4 g protein with at least 9 g sugar.
2. **Fortified high-protein cereal:** no product combines a fortification value of 100 with at least 4 g protein.
3. **Low-sugar, high-protein range:** only 5 of 74 products have at least 4 g protein and at most 5 g sugar.
4. **Sweet cereals:** this segment is crowded, so lower-sugar variants can differentiate.

---

## ⚠️ Limitations
- Small dataset (74 products) and moderate cluster separation.
- Vitamins and Minerals takes only three values (0, 25, 100).
- No sales, price, taste or fibre data, so a gap is not proof of consumer demand.

## 🚀 Future Work
Add serving weights to convert values to a per 100 g basis, include fibre and price, and test cluster stability.
