# Country Macro Dashboard

**[Live app](https://country-macro-dashboard-mcd67k2eaasrakzj2rcwpg.streamlit.app)**

Compares growth, inflation, rates, debt, external balances and FX across **9 economies from 2010 to 2023**. It also classifies each country's macro "regime" (inflation, policy stance, fiscal position, external balance).

![Inflation by country](assets/inflation_by_country.svg)

## Results

- **Turkey's inflation spike** (above 70% in 2022) stands apart from the 2021–23 inflation wave seen in Brazil, the US and Japan
- **One consistent view:** the regime table puts every country on the same scale, so inflation, policy stance and fiscal position compare directly

## What's in the App

- **Country view:** every indicator over time for one country
- **Comparison view:** one indicator across several countries
- **Analytics view:** heatmaps, regime classification and country summaries

## Run It

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

```
data/cleaned/macro_clean.csv   bundled dataset (no API calls at runtime)
src/                           data pull and cleaning scripts
streamlit_app.py               the dashboard
```

Indicator framework and methodology: [METHODOLOGY.md](METHODOLOGY.md)
