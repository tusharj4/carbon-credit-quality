# Carbon Credit Quality Prediction

A system that predicts vegetation health and permanence risk for carbon credit projects using satellite imagery and weather forecasts.

## The problem

Carbon credits only work if the forest stays standing. Right now, buyers have no reliable forward-looking signal for whether the vegetation in a project is healthy or at risk.

## The approach

Three-stage pipeline:
1. **Satellite baseline** — Sentinel-2 NDVI over the project polygon (current vegetation health)
2. **Weather forecast** — 10-day atmospheric variables, VPD and lag features engineered
3. **Risk model** — XGBoost trained on 3 years of ERA5 + Sentinel-2 pairs

## Progress

- [x] Phase 1 — Sentinel-2 NDVI baseline pipeline
- [x] Phase 2 — Weather forecast feature engineering
- [x] Phase 3 — XGBoost vegetation response model with SHAP explainability
- [ ] Phase 4 — Production API

## Results

Western Ghats forest polygon, Karnataka, India:

| Metric | Value |
|---|---|
| NDVI baseline (Nov 2024) | 0.8026 |
| Predicted NDVI (10-day) | 0.54-0.58 |
| Risk rating | HIGH (0.5786) |
| Top stress driver | VPD_14d (SHAP) |
| Training data | 180 scenes, 3 years |

## Key finding

VPD over 14 days is the strongest predictor of NDVI decline (correlation -0.72). Sustained atmospheric dryness, not individual hot days, drives vegetation stress.

## Stack

- Google Earth Engine — Sentinel-2 L2A + ERA5 data access
- XGBoost — vegetation response model
- SHAP — model explainability
- Open-Meteo — 10-day forecast
- Python, numpy, pandas, folium, matplotlib

## Outputs

- `outputs/ndvi_trajectory.png` — 10-day NDVI forecast with VPD and precipitation
- `outputs/shap_importance.png` — SHAP feature importance plot

## Run it

Open notebooks in Google Colab in order:
1. `notebooks/ndvi_baseline.ipynb`
2. `notebooks/carbon_credit_model.ipynb`

Requires a free Google Earth Engine account.

## Why every decision was made this way

Full reasoning documented as I build: [LinkedIn](https://linkedin.com/in/YOUR_HANDLE)
