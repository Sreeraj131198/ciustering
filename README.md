# Cluster Analysis on Iris Dataset

A comprehensive clustering analysis project demonstrating the application of K-Means and Hierarchical clustering algorithms on the famous Iris dataset.

## 📋 Project Overview

This project explores unsupervised machine learning techniques to identify natural groupings within the Iris dataset. By comparing K-Means and Hierarchical clustering approaches, this analysis demonstrates the strengths and use cases of different clustering algorithms.

## 🎯 Objectives

- Implement and compare two clustering algorithms: K-Means and Hierarchical Clustering
- Identify distinct clusters within the Iris dataset
- Visualize clustering results using scatter plots
- Evaluate and compare algorithm performance

## 🛠️ Technologies Used

- **Python 3.x**
- **pandas** - Data manipulation and analysis
- **numpy** - Numerical computing
- **scikit-learn** - Machine learning algorithms
- **matplotlib** - Data visualization
- **seaborn** - Statistical data visualization

## 📊 Dataset

The Iris dataset from sklearn.datasets contains:
- 150 samples of iris flowers
- 4 features: sepal length, sepal width, petal length, petal width
- Original species labels removed for unsupervised learning

## 🔍 Methodology

### 1. Data Preparation
- Loaded the Iris dataset from `sklearn.datasets`
- Dropped the species column to treat it as an unsupervised clustering problem
- Preprocessed data for clustering algorithms

### 2. K-Means Clustering
- Applied K-Means algorithm to identify clusters
- Determined optimal number of clusters (k=3)
- Visualized clusters using scatter plots

### 3. Hierarchical Clustering
- Implemented Agglomerative Hierarchical Clustering
- Created visualizations to show cluster formation
- Compared results with K-Means output

### 4. Visualization
- Generated scatter plots to visualize cluster assignments
- Used different colors to distinguish between clusters
- Analyzed cluster boundaries and overlaps

## 📈 Key Findings

Both algorithms successfully identified **3 distinct clusters** in the Iris dataset:

### K-Means Clustering
- ✅ Better for large datasets
- ✅ Optimal when the number of clusters (k) is known
- ✅ Faster computational speed
- ✅ More efficient for high-dimensional data

### Hierarchical Clustering
- ✅ Better for exploratory analysis
- ✅ Suitable for smaller datasets
- ✅ Reveals hierarchical relationships between clusters
- ✅ No need to specify number of clusters beforehand

### Comparative Analysis
For the Iris dataset specifically, both methods demonstrated similar performance in identifying the natural groupings within the data.

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

### Installation
```bash
# Clone this repository
git clone https://github.com/yourusername/cluster-analysis.git

# Navigate to the project directory
cd cluster-analysis

# Install required packages
pip install -r requirements.txt
```

### Usage
```python
# Run the clustering analysis
python cluster_analysis.py
```

## 📁 Project Structure
```
cluster-analysis/
│
├── cluster_analysis.py       # Main analysis script
├── requirements.txt           # Python dependencies
├── README.md                  # Project documentation
└── visualizations/            # Generated plots and figures
```

## 🎨 Sample Visualizations

The project generates scatter plots showing:
- K-Means cluster assignments
- Hierarchical clustering results
- Comparison between both methods

## 💡 Insights & Conclusions

- Both K-Means and Hierarchical clustering effectively identified the three species groups in the Iris dataset
- K-Means is preferable for large-scale applications requiring speed
- Hierarchical clustering provides valuable insights into data structure and relationships
- Choice of algorithm depends on dataset size, computational resources, and analysis goals

## 🔮 Future Enhancements

- Implement DBSCAN for density-based clustering
- Add elbow method and silhouette analysis for optimal cluster selection
- Include dendrogram visualization for hierarchical clustering
- Perform dimensionality reduction (PCA) before clustering
- Compare with other clustering algorithms (Mean Shift, Gaussian Mixture Models)

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Sreeraj A**
- LinkedIn:www.linkedin.com/in/sreerajjdn

## 🙏 Acknowledgments

- UCI Machine Learning Repository for the Iris dataset
- scikit-learn documentation and community
- Data science community for clustering best practices

---
