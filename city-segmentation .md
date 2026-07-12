# 🏙️ City Segmentation

**Segmenting cities into data-driven categories based on everyday living conditions, to support comparative analysis and decision-making.**

---

## 📌 Project Highlights

| | |
|---|---|
| **Type** | Unsupervised learning (clustering) |
| **Model** | K-Means (k=5) + PCA for visualization |
| **Language / Tools** | Python, pandas, seaborn, scikit-learn |
| **Skills demonstrated** | Feature scaling, correlation analysis, K-Means clustering, dimensionality reduction (PCA), category profiling |
| **Status** | Complete — demo/learning notebook |

---

## 🎯 Objective

Sort cities into groups based on everyday living conditions (e.g. cost of
living, happiness score, average rent) so that similar cities can be
compared, benchmarked, or targeted for relocation/business decisions.

## 🧩 Approach

1. **EDA** — inspected structure, summary statistics, and a correlation
   heatmap of numeric living-condition features.
2. **Feature preparation** — dropped identifier columns (`city_name`,
   `country`) that aren't meaningful for distance-based clustering.
3. **Scaling** — standardized all features so that indicators on very
   different scales (e.g. happiness score vs. average rent) contribute
   equally to clustering distance.
4. **Clustering** — fit K-Means with 5 categories on the scaled features.
5. **Visualization** — reduced to 2 principal components with PCA purely to
   plot the categories (clustering itself uses the full feature set).
6. **Profiling** — computed average feature values per category to interpret
   what each segment represents (e.g. "affordable, high-happiness cities").

## 📈 Results

- Cities split cleanly into 5 visually separable categories in the PCA
  projection.
- Category-level averages (in the notebook) show how each segment differs —
  e.g. some categories trend toward high rent/low happiness, others the reverse.

## 🗂️ Files

| File | Description |
|---|---|
| `city-segmentation.ipynb` | Full notebook — EDA, clustering, PCA visualization, category profiles |
| `city-segmentation.pdf` | Read-only, formatted export of the notebook |

## ⚙️ Requirements

```
python >= 3.9
pandas
matplotlib
seaborn
scikit-learn
```

```bash
pip install pandas matplotlib seaborn scikit-learn
```

## ⚠️ Known Limitations

- **Category count (k=5) wasn't statistically validated** — it was set
  directly rather than chosen via the elbow method or a silhouette score.
  The "right" number of categories could be different.
- **PCA is for visualization only** — the 2D plot necessarily loses
  information from the full feature space, so visually close points aren't
  always as similar as they look.
- **No external validation** — category quality wasn't checked against any
  known ground truth or business labels (there isn't one for this dataset).

## 🚀 Possible Next Steps

- Use the elbow method and/or silhouette score to choose *k* more rigorously.
- Try alternative algorithms (e.g. hierarchical clustering, DBSCAN) as a
  comparison.
- Add descriptive category labels (e.g. "budget-friendly / high satisfaction")
  based on the profiling step, to make results easier to communicate.
