# 🎬 Movie Recommender System

## 🌐 Live Demo

🔗 **Project Deployment Link:**  
👉 [Click here to open the live project](https://ritesh30-ml-movie.streamlit.app/)

---

## 📸 Application Preview

### 🔹 User Interface
![Interface](src/Interface.png)

### 🔹 Recommendation Results
![Results](src/Result.png)

---

## 📌 Overview

The **Movie Recommender System** is a web-based application built using **Python and Streamlit** that suggests movies similar to a user’s selected choice.

It uses **content-based filtering** and **cosine similarity** on movie metadata such as genres, cast, and overview to generate personalized recommendations.  
The application also integrates with the **TMDB API** to fetch and display movie posters, making the system visually engaging and interactive.

---

## ✨ Features

- ✅ Content-Based Movie Recommendation  
- ✅ Machine Learning using Cosine Similarity  
- ✅ Interactive Streamlit Web Interface  
- ✅ Movie poster fetching using TMDB API  
- ✅ Dark themed UI (black background & white text)  
- ✅ Fast and user-friendly  

---

## 🛠️ Technologies Used

**Programming Language:**
- Python  

**Libraries & Tools:**
- Pandas – Data manipulation  
- NumPy – Numerical operations  
- Scikit-learn – Machine learning  
- Requests – API handling  
- Streamlit – Web application framework  
- Pickle – Model and data storage  

---

## ⚙️ How It Works

1. Movie metadata is processed and converted into feature vectors using NLP techniques.  
2. Cosine similarity is calculated between movies.  
3. When a user selects a movie, the system finds the top 5 most similar movies.  
4. Movie posters are fetched from the TMDB API and displayed on the interface.

---

## 🚀 How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/Movie_Recommender_System.git
