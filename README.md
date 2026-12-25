# Statistical Analysis of Cardiotocography Features for Fetal Health Assessment

Term project for **CSE 555 Statistical Data Analysis** (Fall 2026), Gebze Technical University.
**Author:** Hatice Küçükalkan

Cardiotocography (CTG) records the fetal heart rate and uterine contractions. This project asks how well 21 features extracted from CTG recordings separate three expert-assigned classes: Normal, Suspect and Pathological.

📄 [Full report (PDF)](CSE555_Final_Report.pdf) · 📓 [Notebook](CSE555_Final_Project.ipynb)

## Key findings

- **The largest variance is not the most discriminative.** PC3 explains only 8.8% of the variance but has the highest mean Fisher Distance (1.62), ahead of PC1 (0.73) and the best original feature (0.96).
- **LDA separates the classes better than PCA.** The cross-validated balanced accuracy of a 5-NN classifier is 0.77 on the two LDA axes and 0.67 on PC1–PC2.
- **Clustering recovers the classes only weakly.** The best adjusted Rand index is 0.23 (DBSCAN).
- **Sample size changes the t-test decision.** For light decelerations (Normal vs. Pathological), power rises from 0.58 with 36 samples per class to 0.85 with 64.

![PCA and LDA projections](figures/fig12_pca_vs_lda.png)

*Two-dimensional projections by PCA and LDA. Stars mark the class centroids.*

![Eigenvalues and Fisher Distance](figures/fig10_fisher_pca.png)

*Fisher Distance against eigenvalue for each component (a), and compared with the original features (b).*

## Dataset

The [Fetal Health Classification](https://www.kaggle.com/datasets/andrewmvd/fetal-health-classification) dataset from Kaggle is a redistribution of the [UCI Cardiotocography dataset](https://doi.org/10.24432/C51S4N), which is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

| Class | Recordings | Share |
|---|---:|---:|
| Normal | 1,655 | 77.8% |
| Suspect | 295 | 13.9% |
| Pathological | 176 | 8.3% |
| **Total** | **2,126** | |

Cleaning leaves 2,069 recordings.

## Methods

1. **Cleaning:** duplicate and consistency checks, then removal of outliers flagged by both Isolation Forest and LOF within each class
2. **Correlation:** Pearson, Spearman, η², ε² and mutual information
3. **Fisher Distance** of each z-scored feature
4. **PCA**, and the relationship between eigenvalues and Fisher Distance
5. **Projections** onto the two most and two least important eigenvectors
6. **LDA**, compared with PCA using four separability metrics
7. **Clustering:** K-Means, DBSCAN, t-SNE and a self-organising map
8. **Hypothesis testing:** Welch's t-test with 36 and 64 samples per class, and a Monte Carlo power analysis

## Repository contents

```
├── README.md
├── requirements.txt
├── CSE555_Final_Project.ipynb   # all code and outputs
├── CSE555_Final_Report.pdf      # report
├── fetal_health.csv                               # data
└── figures/                                       # figures saved by the notebook
```

## How to run

Tested with Python 3.12. From the project folder:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook CSE555_Final_Project.ipynb
```

If Jupyter asks for a kernel, choose **Python 3**. Then select *Run All*. The notebook takes about a minute and rewrites the images in `figures/`.

**Reproducibility:** the random seed is fixed at 42. The Fisher metrics for the last two principal components may still change slightly between computers, because PC21 has zero variance and contains only rounding noise. This does not affect the conclusions.

## Note

This is a course project and is not intended for clinical use.

## Reference

Campos, D. & Bernardes, J. (2000). *Cardiotocography* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C51S4N
