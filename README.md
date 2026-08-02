# # 📚 Goodreads Books Clustering using Machine Learning

An Unsupervised Machine Learning project that groups similar books from the Goodreads dataset using text mining and clustering techniques. The project analyzes book descriptions, genres, ratings, and other features to discover hidden patterns without using predefined labels.

---

## 📌 Project Overview

With thousands of books available online, readers often struggle to find books that match their interests. Traditional genre-based categorization is often insufficient because books from different genres can share similar themes, writing styles, or target audiences.

This project applies **Unsupervised Machine Learning (Clustering)** to automatically group similar books based on their textual descriptions and other important features.

---

## 🎯 Problem Statement

To identify meaningful clusters of books from the Goodreads dataset using unsupervised learning techniques so that similar books can be grouped together, enabling better recommendations and content discovery.

---

## 📂 Dataset

**Dataset:** Goodreads Books Dataset

The dataset contains information such as:

- Book Title
- Author
- Description
- Average Rating
- Number of Ratings
- Genres
- Publication Information

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- NLTK

---

## 📖 Machine Learning Techniques

### Feature Engineering

- Text Cleaning
- Tokenization
- Stopword Removal
- Lemmatization
- TF-IDF Vectorization
- Feature Scaling

---

## 🤖 Clustering Algorithms Used

### 1. K-Means Clustering
- Elbow Method for selecting optimal K
- Silhouette Score Evaluation
- Hyperparameter tuning

### 2. Agglomerative Clustering
- Hierarchical clustering
- Dendrogram Visualization
- Silhouette Score Evaluation

### 3. DBSCAN
- Density-based clustering
- Noise point detection
- Hyperparameter tuning using different values of:
  - eps
  - min_samples

---

## 📊 Evaluation Metrics

Since clustering is an unsupervised learning task, the following evaluation metrics were used:

- Silhouette Score
- Inertia (K-Means)
- Elbow Method
- Dendrogram Analysis
- Cluster Size Distribution

---

## 📈 Exploratory Data Analysis

The project includes:

- Dataset inspection
- Missing value analysis
- Feature distributions
- Rating analysis
- Genre analysis
- Text preprocessing
- TF-IDF feature generation

---

## 📁 Project Structure

```
├── Copy_of_Clustering_Project.ipynb
├── goodreads_data.csv
├── README.md
```

---

## 🚀 Workflow

1. Import libraries
2. Load dataset
3. Data cleaning
4. Exploratory Data Analysis
5. Text preprocessing
6. TF-IDF feature extraction
7. Feature scaling
8. Model building
9. Hyperparameter tuning
10. Cluster evaluation
11. Result visualization

---

## 📊 Visualizations

The notebook includes several visualizations such as:

- Distribution plots
- Correlation analysis
- Elbow Curve
- Dendrogram
- Cluster Distribution
- Silhouette Score comparison

---

## 💡 Key Highlights

- Unsupervised Machine Learning project
- Natural Language Processing (NLP)
- TF-IDF Vectorization
- Multiple clustering algorithms
- Hyperparameter optimization
- Cluster evaluation using Silhouette Score
- Book similarity discovery

---

## ▶️ How to Run

### Clone Repository

```bash
git clone https://github.com/your-username/Goodreads-Books-Clustering.git
```

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy nltk
```

### Run Notebook

Open the notebook using Jupyter Notebook or Google Colab.

```
Copy_of_Clustering_Project.ipynb
```

---

## 📌 Future Improvements

- Add Book Recommendation System
- Interactive Dashboard using Streamlit
- Topic Modeling with LDA
- Word Embeddings (Word2Vec/BERT)
- Automatic Cluster Naming
- Model Deployment

---

## 👨‍💻 Author

**Pranav Deol**

---
