# 🎬 Netflix Recommendation System using TF-IDF and Cosine Similarity

This project builds a content-based Netflix recommendation system using Natural Language Processing (NLP) techniques. The system recommends similar movies and TV shows based on textual metadata such as genres, cast, directors, countries, and descriptions.

## 📌 Project Overview

Recommendation systems are widely used by streaming platforms to personalize user experiences. In this project, a Netflix recommendation engine was developed using:

- TF-IDF Vectorization
- Cosine Similarity
- Content-Based Filtering

The system identifies similar Netflix titles by analyzing textual features and calculating similarity scores between titles.

---

# 📊 Dataset Information

The dataset contains Netflix movies and TV shows with features such as:

- Title
- Director
- Cast
- Country
- Genre
- Description
- Rating
- Duration
- Release Year
- Content Type

The dataset was cleaned and preprocessed before building the recommendation model.

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- TF-IDF Vectorizer
- Cosine Similarity
- NLP
- Matplotlib
- Seaborn

---

# 🔍 Methodology

## 1. Data Cleaning

The dataset was processed by:

- Removing duplicates
- Handling missing values
- Cleaning text columns
- Combining important textual features

---

## 2. Feature Engineering

A combined text feature was created using:

- Title
- Genre
- Director
- Cast
- Country
- Description

These features were merged into a single text column to improve recommendation quality.

---

## 3. TF-IDF Vectorization

TF-IDF (Term Frequency-Inverse Document Frequency) was applied to transform textual data into numerical vectors.

This method helps measure the importance of words across Netflix titles.

---

## 4. Cosine Similarity

Cosine similarity was used to calculate similarity scores between titles.

The recommendation system returns the most similar movies or TV shows based on content similarity.

---

# ✅ Example Recommendation

If the user searches for:

```python
recommend_movies("Stranger Things")
