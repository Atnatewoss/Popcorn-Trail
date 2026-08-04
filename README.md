# Popcorn-Trail 🍿

A movie recommendation engine that suggests movies you'll love. Popcorn-Trail explores two classic recommendation approaches built on a large dataset of movies released between 2000 and 2026.

## How It Works

Two recommendation strategies are implemented under `algorithm/`:

- **[Content-Based Filtering](algorithm/content-based-filtering/readme.md)** — Looks at the movie itself (genre, actors, plot, director) and recommends similar-looking movies.
- **[Collaborative Filtering](algorithm/collaborating-filtering/readme.md)** — Looks at what people do, not what the movie is. If many viewers of Movie A also watched Movie B, the system links them, even if the two look nothing alike on paper. This is "people like you also liked this" — the idea behind Netflix's famous $1M Netflix Prize win.

## Dataset

The project uses the [Movies Dataset 2000–2026](https://www.kaggle.com/datasets/sumitkumar1802/movies-dataset2000-2026) from Kaggle, fetched via `kagglehub`.

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/Atnatewoss/Popcorn-Trail.git
   cd Popcorn-Trail
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install kagglehub
   ```

4. Download the dataset:

   ```bash
   python load_data.py
   ```

## Project Structure

```
Popcorn-Trail/
├── algorithm/
│   ├── content-based-filtering/
│   └── collaborating-filtering/
├── load_data.py          # Downloads the Kaggle movie dataset
└── README.md
```

## Roadmap

- [ ] Implement content-based filtering
- [ ] Implement collaborative filtering
- [ ] Combine both into a hybrid recommender
