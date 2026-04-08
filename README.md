# Carbon Credit Quality Prediction

A system that predicts vegetation health and permanence risk for carbon credit projects using satellite imagery and weather forecasts.

## The problem

Carbon credits only work if the forest stays standing. Right now, buyers have no reliable forward-looking signal for whether the vegetation in a project is healthy or at risk.

## The approach

Three-stage pipeline:
1. **Satellite baseline** — Sentinel-2 NDVI over the project polygon (current vegetation health)
2. **Weather forecast** — 10-day atmospheric variables from ERA5 (drought, heat stress signals)
3. **Risk model** — XGBoost trained on historical weather + NDVI pairs to predict permanence risk

## Progress

- [x] Phase 1 — Sentinel-2 NDVI baseline pipeline
- [ ] Phase 2 — Weather forecast feature engineering
- [ ] Phase 3 — Vegetation response model
- [ ] Phase 4 — Permanence risk scorer

## Results so far

Western Ghats forest polygon (Karnataka, India):
- Scene: Sentinel-2A, 2024-11-06
- Cloud cover: 25.42%
- NDVI baseline: **0.8026** (dense healthy vegetation)

## Stack

- Google Earth Engine — satellite data access
- Sentinel-2 L2A — 10m multispectral imagery
- Python, numpy, folium
- XGBoost (next)

## Run it

Open `notebooks/ndvi_baseline.ipynb` in Google Colab.

Requires a free Google Earth Engine account.

## Why every decision was made this way

Full reasoning documented as I build: [LinkedIn](https://linkedin.com/in/YOUR_HANDLE)
