# 🎬 Movie Recommendation System

A Machine Learning-based Movie Recommendation System that suggests similar movies using **Content-Based Filtering** and **Cosine Similarity**.

## 🌐 Live Demo

🚀 Try the deployed application:

https://movie-recommendation-system-a95j.onrender.com/

## 📓 Google Colab Notebook

View the complete project development and model-building process:

https://colab.research.google.com/drive/1bCwmQe0unSedkuGvDxdyuRtbp0oN0uIO?usp=sharing

## 📖 Project Overview

This project recommends movies similar to a movie selected by the user. The recommendation engine analyzes movie metadata such as genres, keywords, cast, crew, and overview to find movies with similar characteristics.

The system uses:

- Content-Based Filtering
- Natural Language Processing (NLP)
- Count Vectorization
- Cosine Similarity

## ✨ Features

- Recommend movies based on user selection
- Fast recommendation generation
- Interactive web interface
- Content-based recommendation engine
- Precomputed similarity matrix for better performance

## 🛠️ Tech Stack

### Machine Learning
- Python
- Pandas
- NumPy
- Scikit-learn
- Pickle


### Deployment
- Render

## 📊 Dataset

https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata

## ⚙️ Working Process

### 1. Data Collection
Movie metadata is collected from the TMDB dataset.

### 2. Data Preprocessing
- Remove unnecessary columns
- Handle missing values
- Extract important information

### 3. Feature Engineering
Important movie attributes are combined into a single tag column:

- Genres
- Keywords
- Cast
- Director
- Overview

### 4. Text Vectorization
The combined tags are converted into numerical vectors using CountVectorizer.

### 5. Similarity Calculation
Cosine Similarity is used to calculate similarity between movies.

### 6. Recommendation
When a user selects a movie:
- Find its similarity scores
- Sort movies by similarity
- Return top recommended movies

## 📂 Project Structure

```text
Movie-Recommendation-System/
│
├── app.py
├── movies.pkl
├── similarity.pkl
├── requirements.txt
├── README.md
│
├── templates/
│   └── index.html

```

## 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/Ab3229/Movie-Recommendation-System.git
```

### Move to Project Directory

```bash
cd Movie-Recommendation-System
```

### Create Virtual Environment

```bash
python -m venv .venv
```

### Activate Environment

Windows:

```bash
.venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Application

```bash
python app.py
```

## 🔮 Future Improvements

- Movie posters using TMDB API
- User authentication
- Personalized recommendations
- Hybrid recommendation system
- Cloud database integration

## 👨‍💻 Author

**Abhishek Agrawal**

GitHub: https://github.com/Ab3229

LinkedIn: Add Your LinkedIn Profile

## ⭐ Support

If you found this project useful, please give it a ⭐ on GitHub.

Happy Coding! 🚀
