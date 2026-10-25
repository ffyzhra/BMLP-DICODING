# Fraud Pattern Analysis: Clustering + Classification

Final submission for Dicoding's *Belajar Machine Learning untuk Pemula* (BMLP) class. Two notebooks work on a dataset of bank transaction behaviour:

1. **Clustering**: find natural customer/transaction segments with no labels.
2. **Classification**: train models that predict those segments for new data.

## 1. Clustering ([notebook](./%5BClustering%5D_Submission_Akhir_BMLP_Fayza_Azzahra.ipynb))

- Data cleaning, encoding and scaling
- Optimal *k* chosen with the **Elbow method** (`KElbowVisualizer`)
- **K-Means** clustering, **silhouette score 0.57**
- **PCA** for 2-D visualisation and interpretation of each cluster
- Inverse-transformed output saved for the next step: `data_clustering.csv`, `data_clustering_inverse.csv`

## 2. Classification ([notebook](./%5BKlasifikasi%5D_Submission_Akhir_BMLP_Fayza_Azzahra.ipynb))

- Train/test split on the clustered data
- **Decision Tree** and **Random Forest** classifiers
- Hyperparameter tuning with **GridSearchCV**
- Evaluation with accuracy, precision, recall and F1
- Saved model: `decision_tree_model.h5`

## Tech stack

Python · pandas · scikit-learn · Yellowbrick · Matplotlib · Seaborn · Jupyter

## Author

**Fayza Azzahra** · [GitHub](https://github.com/ffyzhra) · [LinkedIn](https://www.linkedin.com/in/ffyzhra)
