# 🎬 Movie Rating Prediction: From Raw Data to a Web App

Can you predict how a movie will be rated on IMDb **before it is released**?
This end-to-end machine-learning project answers that in three stages: building the dataset from scratch, training and comparing models, and serving the final model in a web app.

**Team:** Ziv Nagad & Tiferet Baluka · Data Mining & Machine Learning courses, Ariel University

**Tools:** Python · Pandas · NumPy · scikit-learn · BeautifulSoup · REST APIs · Flask · Jupyter

---

## The pipeline

| Stage | What we did | Folder |
|---|---|---|
| **1 · Data collection** | Built a dataset of **5,000 movies** by combining the IMDb public datasets, Wikipedia scraping (language, country, budget, box office) and the OMDb API (plot). Ranked titles by a `rating × log(votes)` success score. | [`1-data-collection/`](1-data-collection) |
| **2 · Modeling** | Engineered features available *before* release (genre, runtime, release year, country, language). Compared ElasticNet and Random Forest with 10-fold cross-validation. | [`2-model/`](2-model) |
| **3 · Deployment** | A Flask app with an input form and a `/predict` API endpoint that validates the user's input and returns a predicted rating from the trained model. | [`3-web-app/`](3-web-app) |

## Results (10-fold cross-validation)

| Model | RMSE | MAE | R² |
|---|---|---|---|
| ElasticNet *(final, deployed)* | 1.139 | 0.874 | 0.225 |
| Random Forest | 1.112 | 0.848 | 0.262 |

Without any post-release information (votes, reviews, box office), the model predicts a movie's rating within about **0.85 points** on average on IMDb's 1–10 scale.

## Quick start

```bash
cd 3-web-app
pip install -r requirements.txt
python api.py          # then open http://localhost:5000
```

Each folder has its own README with full details.
