# Movie Recommender System

A content-based movie recommendation system built with Streamlit that suggests similar movies based on user selection.

## Features

- **Movie Selection**: Choose from a comprehensive dropdown list of movies
- **Smart Recommendations**: Get 5 similar movie recommendations based on content similarity
- **Visual Interface**: Displays movie posters alongside recommendations
- **Real-time API Integration**: Fetches movie posters from TMDB (The Movie Database)

## Prerequisites

Before running the application, you need to download the required data files:

### Required Files
1. **similarity.pkl** - Contains the movie similarity matrix
   - Download from: https://drive.google.com/file/d/19oTdYv-F-mHFKsQmOmPIvEJle7_w5wry/view?usp=sharing

2. **movies.pkl** - Contains the movies dataset (already included as movie_dict.pkl)
   - Rename `movie_dict.pkl` to `movies.pkl` if needed

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd movies-recom-system
```

2. Install required dependencies:
```bash
pip install streamlit pickle requests pandas numpy scikit-learn
```

3. Download the similarity.pkl file and place it in the project directory.

## Usage

1. Make sure all required files are in the project directory:
   - `app.py` (main application)
   - `similarity.pkl` (similarity matrix)
   - `movies.pkl` (movie dataset)

2. Run the Streamlit application:
```bash
streamlit run app.py
```

3. Open your browser and navigate to the local URL provided (usually `http://localhost:8501`)

4. Select a movie from the dropdown and click "Show Recommendation" to get similar movie suggestions.

## How It Works

The system uses:
- **Content-Based Filtering**: Recommends movies based on similarity scores
- **Cosine Similarity**: Calculates similarity between movies using feature vectors
- **TMDB API**: Fetches movie posters for visual representation
- **Pickle Files**: Stores pre-computed similarity matrix and movie data for efficient loading

## File Structure

```
movies-recom-system/
├── app.py              # Main Streamlit application
├── similarity.pkl      # Movie similarity matrix (download required)
├── movies.pkl          # Movie dataset (rename from movie_dict.pkl)
├── movie_dict.pkl      # Original movie dataset
├── README.md           # This file
└── .gitignore          # Git ignore file
```

## Dependencies

- `streamlit` - Web application framework
- `pickle` - Python object serialization
- `requests` - HTTP library for API calls
- `pandas` - Data manipulation (implied from movie data structure)
- `numpy` - Numerical operations (implied from similarity calculations)
- `scikit-learn` - Machine learning library (implied from similarity computation)

## API Configuration

The application uses The Movie Database (TMDB) API with the following endpoint:
- Base URL: `https://api.themoviedb.org/3/movie/`
- Poster base URL: `https://image.tmdb.org/t/p/w500/`

## Notes

- The similarity.pkl file contains pre-computed cosine similarity scores between movies
- The system recommends the top 5 most similar movies (excluding the selected movie)
- Movie posters are fetched dynamically from TMDB API
- Ensure you have an active internet connection for poster fetching

Download the file Similarity.pkl
https://drive.google.com/file/d/19oTdYv-F-mHFKsQmOmPIvEJle7_w5wry/view?usp=sharing
