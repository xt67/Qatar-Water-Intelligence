# Vercel dashboard

Set the Vercel Root Directory to `web`, framework to Other, and deploy the default branch.
This browser dashboard uses copies of the committed `data/water_stations_qatar_clean.csv`,
`data/station_clusters.csv` and `data/ml_summary.json` as of 18 November 2026.
Refresh these copies after rerunning the Python pipeline. It is not a live feed.

Includes capacity rankings, concentration, station search/type filters and full CSV download.
The original Streamlit app and pipeline remain available. Serve locally using
`python -m http.server 8080 --directory web` from the repository root.
