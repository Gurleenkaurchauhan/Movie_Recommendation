# Movie Recommendation System

This project is a Movie Recommendation System built using Python, pandas, scikit-learn, and NLP techniques. It uses content-based filtering to recommend similar movies based on features like genres, cast, keywords, and movie overviews.

## Features

- Data loading and merging (tmdb_5000_movies.csv and tmdb_5000_credits.csv)
- Feature extraction and transformation (overview, genres, cast, crew, keywords)
- Text preprocessing (removal of stopwords, stemming, lowercasing, etc.)
- Creation of a combined "tags" column for meaningful content representation
- Vectorization using CountVectorizer
- Similarity computation using Cosine Similarity
- Function to recommend top 5 similar movies based on user input
- Model serialization using Pickle for deployment

## Dataset

The dataset used is the [TMDb 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata), which contains metadata on 5000 movies, including overviews, cast, crew, genres, and keywords.
