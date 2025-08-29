# Mall Customers Clustering

This project demonstrates **unsupervised learning** techniques using **K-Means** and **Hierarchical Clustering** on the Mall Customers dataset to segment customers into meaningful groups.  
The analysis also includes **PCA for dimensionality reduction**, the **Elbow method** for finding optimal clusters, and evaluation metrics (**Silhouette Score** & **Davies-Bouldin Index**).

---

##  Project Structure

``` bash
Mall-Customers-Clustering/
│── clustering.ipynb            # Main analysis notebook
│── LICENSE                     # MIT License
│── README.md                   # Project documentation
│── requirements.txt            # Python dependencies
└── mall-customers-dataset/     # Dataset folder
    └── Mall_Customers.csv      # Dataset file
```
---

## How to Run

1. Clone the repository:
```bash
git clone https://github.com/AminaHabiba/Mall-Customers-Clustering.git
cd Mall-Customers-Clustering
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Open Jupyter Notebook:
```bash
jupyter notebook clustering.ipynb
```

## Methods Used

- Data Preprocessing
   - Encoding categorical variables
   - Standardization
- Dimensionality Reduction
   - PCA (2D visualization)
- Clustering Algorithms
   - K-Means Clustering
   - Hierarchical Clustering (Agglomerative)
- Evaluation
   - Silhouette Score
   - Davies-Bouldin Index

## Requirements

- numpy
- pandas
- matplotlib
- seaborn
- scikit-learn
- scipy

## Results

- Optimal number of clusters identified using Elbow method.
- Visual comparison of KMeans and Hierarchical Clustering in PCA-reduced space.
- Evaluation metrics show clustering quality.

## Author

**Amina Habiba**

- GitHub: [github.com/AminaHabiba](https://github.com/AminaHabiba)  
- LinkedIn: [linkedin.com/in/aminahabiba](https://www.linkedin.com/in/aminahabiba)

## License

This project is licensed under the [MIT License](./LICENSE).  
Copyright (c) 2025 Amina Habiba