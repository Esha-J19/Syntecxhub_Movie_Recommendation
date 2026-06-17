# Movie Recommendation System

A Content-Based Movie Recommendation System built using the TMDB 5000 Movies Dataset obtained from Kaggle. The system recommends movies based on their similarity in genres, keywords, cast, director, and plot overview.

---

## Project Overview

This project uses Natural Language Processing (NLP) techniques and Machine Learning concepts to recommend movies similar to a user's selected movie.

The recommendation engine analyzes movie metadata and identifies movies with similar characteristics using Count Vectorization and Cosine Similarity.

---

## Dataset

The project uses:

- `tmdb_5000_movies.csv`
- `tmdb_5000_credits.csv`

Dataset features include:

- Genres
- Keywords
- Overview
- Cast
- Crew
- Ratings
- Runtime
- Language Information

---

##  Exploratory Data Analysis (EDA)

The following analyses were performed:

- Missing Value Analysis
- Duplicate Record Detection
- Movie Rating Distribution
- Runtime Distribution
- Language Distribution
- Genre Analysis

---

## Data Preprocessing

The following preprocessing steps were applied:

1. Merged Movies and Credits datasets.
2. Selected relevant features:
   - Genres
   - Keywords
   - Overview
   - Cast
   - Crew
3. Extracted:
   - Top Cast Members
   - Director Information
4. Removed spaces from multi-word names.
5. Created a combined feature column (`tags`) for recommendation.

---

## Recommendation Method

This project implements **Content-Based Filtering**.

### Workflow

1. Create movie tags using metadata.
2. Convert text data into numerical vectors using CountVectorizer.
3. Compute similarity between movies using Cosine Similarity.
4. Recommend the most similar movies.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Pickle

---

## Project Structure

```text
Movie-Recommendation-System/
│
├── Movie_Recommendation_System.ipynb
├── tmdb_5000_movies.csv
├── tmdb_5000_credits.csv
├── movies.pkl
├── similarity.pkl
└── README.md
```

---

## How to Run

### Clone Repository

```bash
git clone https://github.com/Esha-J19/Syntecxhub_Movie_Recommendation.git
cd movie-recommendation-system
```

### Install Dependencies

```bash
pip install pandas numpy matplotlib scikit-learn
```

### Run Notebook

Open:

```text
Movie_Recommendation_System.ipynb
```

and execute all cells.

---

## Sample Usage

```python
recommend("Avatar")
```

### Example Output

```text
Guardians of the Galaxy
John Carter
Star Trek
Star Trek Into Darkness
Aliens vs Predator: Requiem
```

---

## Key Concepts Used

- Content-Based Recommendation
- Feature Engineering
- NLP Text Processing
- Count Vectorization
- Cosine Similarity
- Data Cleaning and Analysis

---

## Future Improvements

- Streamlit Web Application
- Movie Poster Integration
- TMDB API Integration
- Hybrid Recommendation System
- User-Based Collaborative Filtering

