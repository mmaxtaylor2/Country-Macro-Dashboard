# Country Macro Dashboard

**Skills:** Python (pandas, Plotly) · Streamlit · IMF and World Bank data · macro indicator analysis

**Keywords:** Macroeconomic analysis · Country risk · Data visualization · Dashboard development · Economic indicators

**[Live app](https://country-macro-dashboard-mcd67k2eaasrakzj2rcwpg.streamlit.app)**

I wanted one place to compare growth, inflation, rates, debt, external balances and FX across countries without pulling up five different databases. The dashboard covers 9 economies from 2010 to 2023 and sorts each one into a macro "regime."

![Inflation by country](assets/inflation_by_country.svg)

**What I found**
- **Turkey is in a category of its own.** Inflation hit 72% in 2022 and was still 55% in 2023, far above the 2021–23 wave in Brazil, the U.S. and elsewhere
- **The regime table puts every country on the same scale** (inflation, policy stance, fiscal position, external balance), which makes it quick to see who is tightening into a fiscal deficit

**What's in the app:** a country view (every indicator over time), a comparison view (one indicator across countries) and an analytics view (heatmaps, regime labels and country summaries).

**Run it:**
```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

**Notes:** the cleaned dataset ships with the repo (`data/cleaned/macro_clean.csv`), so the app makes no API calls. Indicator definitions: [METHODOLOGY.md](METHODOLOGY.md).

## Pipeline

```mermaid
flowchart LR
    S0["IMF and World Bank<br/>indicators"]
    S1["Clean and align<br/>9 countries, 2010–23"]
    S2["Regime rules<br/>inflation, policy, fiscal"]
    S3["Streamlit dashboard"]
    S0 --> S1 --> S2 --> S3
```
