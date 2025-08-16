# 🎬 Movie Recommendation System using GenAI

## 📌 Project Overview
This project implements a **Movie Recommendation System** powered by **Generative AI embeddings**.  
It leverages **Sentence Transformers** to capture semantic meaning from movie descriptions, genres, cast, and crew, enabling **smarter recommendations** beyond keyword matching.  
Additionally, a **Hybrid Personalized Recommendation** feature is introduced, allowing users to select multiple liked movies to generate customized recommendations.

---

## 🚩 Problem Statement
With the rapid growth of digital streaming platforms, viewers often struggle to discover movies that truly match their interests and preferences. Traditional recommendation systems rely mainly on popularity or keyword matching, which fail to capture deeper context, genres, and semantic meaning. This results in generic or repetitive suggestions rather than **personalized recommendations** that align with user tastes.

---

## 🎯 Objectives
- To design a recommendation engine that **understands movie semantics** using embeddings.  
- To provide **personalized recommendations** based on user-selected movies.  
- To compare traditional methods (TF-IDF, CountVectorizer) with **GenAI-based approaches**.  
- To improve the overall **user experience** in movie discovery.  

---

## 📂 Dataset
The project uses **TMDb (The Movie Database)** dataset containing two CSV files:  

1. **tmdb_movies.csv** – Contains details like movie title, genres, overview, tagline, etc.  
2. **tmdb_credits.csv** – Contains information about cast and crew.  

These datasets were merged and processed to extract meaningful features for recommendations.  

---

## ⚙️ Methodology
1. **Data Preprocessing** – Merging datasets, handling missing values, and extracting relevant features.  
2. **Feature Engineering** – Combining overview, tagline, genres, cast, crew, and keywords into a text feature.  
3. **Modeling Approaches**  
   - **CountVectorizer & TF-IDF (Baseline)** – Bag-of-Words representation for movie similarity.  
   - **Sentence Transformer Embeddings (GenAI)** – Semantic embeddings for context-aware similarity.  
   - **Hybrid Personalized Model** – Averaging embeddings of multiple liked movies to create a user preference profile.  
4. **Similarity Computation** – Using **Cosine Similarity** to find top similar movies.  

---

## 🚀 Features
- Content-based recommendations using **CountVectorizer/TF-IDF**.  
- Advanced **semantic recommendations** using **Sentence Transformers**.  
- **Hybrid personalized recommendations** based on multiple liked movies.  
- Scalable approach suitable for real-world movie platforms.  

---

## 🔑 Key Difference: GenAI vs Hybrid Personalized
| Aspect | GenAI (Sentence Transformer) | Hybrid Personalized |
|--------|-------------------------------|---------------------|
| Input  | One selected movie | Multiple liked movies |
| Output | Similar movies (content-based) | Personalized recommendations |
| Strength | Captures semantic meaning | Captures **user taste profile** |
| Limitation | Limited to one movie | Needs multiple user inputs |

---

## 🛠️ Technologies Used
- **Python**  
- **Pandas, NumPy** (Data Preprocessing)  
- **Scikit-learn** (TF-IDF, Cosine Similarity)  
- **Sentence Transformers (HuggingFace)**  
- **Matplotlib/Seaborn** (Data Visualization)  
- **Jupyter Notebook**  

---

## 📊 Results
- **TF-IDF/CountVectorizer**: Worked well for keyword-based similarity but failed in capturing meaning.  
- **Sentence Transformers (GenAI)**: Produced **context-aware recommendations** with higher relevance.  
- **Hybrid Personalized Model**: Delivered **best user experience**, combining multiple movie preferences into personalized suggestions.  

---

## 🖼️ Example Output
If the user likes **"Inception"** and **"The Dark Knight"**,  
the system recommends:  
- *Interstellar*  
- *Shutter Island*  
- *Memento*  

These suggestions capture both **sci-fi** and **thriller** elements.  

---

## 📌 Future Enhancements
- Integrating **collaborative filtering** with user ratings.  
- Deploying the system as a **web app** using Streamlit or Flask.  
- Improving embeddings with **LLM-based summarization of plots**.  

---
