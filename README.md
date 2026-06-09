# 🎬 Movie Recommendation Engine

A content-based movie recommendation system that suggests similar movies
using **Cosine Similarity** on TF-IDF vectorized movie metadata.

---

## 🚀 How It Works

1. **Load Data** — Loads movie dataset containing titles and metadata
2. **Clean Data** — Handles missing values and preprocesses text features
3. **Vectorize** — Converts movie metadata into numerical vectors using TF-IDF
4. **Cosine Similarity** — Computes similarity scores between all movie vectors
5. **Recommend** — Returns top similar movies for any given input title
6. **Fuzzy Matching** — Uses `difflib.get_close_matches` to handle typos
   and partial movie name inputs gracefully

---

## 🧠 Core ML Concept

Cosine similarity measures the angle between two vectors in n-dimensional
space. For movies A and B represented as vectors:

similarity = (A · B) / (||A|| × ||B||)

A score of 1 means identical, 0 means completely different.
This allows the system to rank movies by content closeness
rather than just keyword matching.

---

## 📁 Project Structure
movie-recommendation-engine/
│
├── movie.csv                  # Movie dataset
├── movie_recommendation.ipynb # Main notebook
└── README.md                  # Project documentation

---

## 📊 Dataset

- **Source:** [Movies Dataset — Kaggle](https://www.kaggle.com/datasets/harshshinde8/movies-csv)
- **Content:** Movie titles and metadata used for content-based filtering

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data loading and cleaning |
| Scikit-learn | TF-IDF Vectorization |
| NumPy | Numerical computations |
| difflib | Fuzzy title matching |

---

## ▶️ How To Run

1. Clone the repository:
```bash
git clone https://github.com/Dixitjoy08/movie-recommendation-engine.git
```

2. Install dependencies:
```bash
pip install pandas scikit-learn numpy
```

3. Open the notebook:
```bash
jupyter notebook movie_recommendation.ipynb
```

4. Run all cells and enter a movie name when prompted

---

## 💡 Example

Enter movie name: Inception
Top 5 Recommendations:

1 . Highlander: Endgame
2 . Treasure Planet
3 . The Dark Knight Rises
4 . The Last Samurai
5 . Don Jon
6 . Hesher
7 . In Dreams
8 . Looper

---

## 👨‍💻 Author

**Joy Dixit**
- GitHub: [Dixitjoy08](https://github.com/Dixitjoy08)
- LinkedIn: [joy-dixit-a215b127b](https://linkedin.com/in/joy-dixit-a215b127b)
