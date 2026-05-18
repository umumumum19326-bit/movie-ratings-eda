# Top-Rated Movies EDA

Exploratory analysis of ~30,000 top-rated movies: ratings distributions, correlations, and **IQR outlier detection**.

## Dataset

`data/top_rated_movies.csv`

| Column | Description |
|--------|-------------|
| id | Movie identifier |
| overview | Plot summary |
| popularity | Popularity score |
| release_date | Release date |
| vote_average | Average user rating |
| vote_count | Number of votes |

## What this project shows

- Structured EDA workflow in Jupyter
- Correlation analysis between popularity, ratings, and vote counts
- IQR-based outlier detection on numeric features
- Clear visualizations with Matplotlib and Seaborn

## How to run

Copy the dataset once (if missing):

```powershell
Copy-Item "$env:USERPROFILE\Downloads\top_rated_movies.csv" "data\top_rated_movies.csv"
# or: C:\Users\umumu\portfolio\setup_repos.ps1
```

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook movie_ratings_eda.ipynb
```

## Author

**Usman Mustafa** — [GitHub](https://github.com/umumumum19326-bit)
