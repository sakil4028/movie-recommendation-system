# Movie Recommendation System

A web-based Movie Recommendation System built using Flask and Machine Learning techniques. The application recommends movies similar to a selected movie using content-based filtering and similarity analysis.

---

## Features

- User authentication (Login & Registration)
- Movie recommendation engine
- Search for movies
- Similar movie suggestions
- Responsive user interface
- Machine learning model integration

---

## Tech Stack

### Backend
- Python
- Flask

### Machine Learning
- Pandas
- NumPy
- Scikit-learn

### Frontend
- HTML
- CSS
- Bootstrap
- JavaScript

### Database
- SQLite

---

## Project Structure

```bash
movie-recommendation-system/
│
├── app.py
├── requirements.txt
├── userdata.db
│
├── Dataset/
│   ├── tmdb_5000_movies.csv
│   ├── tmdb_5000_credits.csv
│   ├── ratings_small.csv
│   └── links_small.csv
│
├── model/
│   ├── movie_encoder.pkl
│   ├── similar_movies.pkl
│   └── combined.pkl
│
├── templates/
│   ├── login.html
│   ├── register.html
│   ├── home.html
│   └── recommendation.html
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
└── README.md
