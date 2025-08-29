# Divvy Bike Availability Forecast (Real-Time + ML + Tableau)

End-to-end project to fetch **Chicago Divvy** real-time station status (GBFS), build a small historical snapshot dataset, train a simple ML model to predict bike availability ~30 minutes ahead, and export results for a **Tableau Public** dashboard.

## Quick Start (Google Colab)

1. Open the notebook `Divvy_Bike_Forecast.ipynb` in **Google Colab**.
2. Run the cells from top to bottom.
3. The notebook will:
   - Fetch real-time **station_status.json**
   - (Optionally) simulate multiple snapshots with timestamps
   - Fetch **station_information.json** and merge metadata
   - Do lightweight EDA
   - Train a tiny baseline model (LinearRegression) for demo
   - Export `divvy_predictions_for_tableau.csv` for Tableau

> Tip: To collect *true* historical data, re-run the snapshot cell periodically (e.g., every 10–15 minutes) and append to a CSV or SQLite DB.

## Files

- `Divvy_Bike_Forecast.ipynb` — main Colab-friendly notebook
- `requirements.txt` — Python dependencies (if running locally)
- `.gitignore` — ignores common caches and data files

## How to Publish on GitHub (Beginner-Friendly)

**Method A — Upload via GitHub Web (Easiest)**
1. Create a GitHub account (if not already).
2. Click **New** repository → name it (e.g., `divvy-bike-forecast`), choose **Public**, click **Create repository**.
3. On the repo page, click **Add file → Upload files**.
4. Drag & drop the project files (including this notebook) or click **choose your files**.
5. Add a commit message (e.g., "Initial commit") and click **Commit changes**.
6. (Optional) Click **Settings → General → Topics** and add tags: `data-analytics`, `python`, `tableau`, `machine-learning`.

**Method B — Push from Google Colab using Git (Advanced)**
1. In Colab, open a new code cell and run:
   ```bash
   !git config --global user.name "Your Name"
   !git config --global user.email "you@example.com"
   ```
2. Create a **Personal Access Token (classic or fine-grained)** in GitHub (Developer settings → Personal access tokens) with `repo` permissions. Copy the token (keep it secret).
3. In Colab, run:
   ```bash
   # Replace <USER> and <REPO> with your GitHub username and repo name
   !git init
   !git remote add origin https://github.com/<USER>/<REPO>.git
   !git add .
   !git commit -m "Initial commit from Colab"
   # This will prompt for username and password → use your GitHub username and the TOKEN as the password
   !git push -u origin master
   ```
   If the default branch is `main`, use `main` instead of `master`.

## Tableau Public (High-Level)
1. Open **Tableau Public**, choose **Text file**, and load `divvy_predictions_for_tableau.csv`.
2. Build a **Map** (lat/lon) sized/colored by predicted availability.
3. Add a **Time Series** chart of predictions by timestamp.
4. Create a **Dashboard** combining map + time series.
5. Click **File → Save to Tableau Public** to publish.

---

Created: 2025-08-28
