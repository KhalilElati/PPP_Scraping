# Tunisian Real-Estate Market Scraper & Analysis

Scrapers that collect real-estate listings from two Tunisian classifieds sites, **tunisie-annonce.com** and **tayara.tn**, then turn them into structured JSON and analyse the market in a Jupyter notebook (prices, surfaces, property types and a choropleth map by governorate).

Team project with two teammates. I set up the project and wrote the **tunisie-annonce** scraper; teammates built the tayara scraper (Selenium) and the visualisation notebook.

**Stack:** Python · Requests · BeautifulSoup · Selenium · pandas · matplotlib · seaborn · GeoPandas · Jupyter

## How it works

| Step | File | What it does |
|---|---|---|
| 1. Collect links | `detail_links.py` | Finds every listing-detail link on the tunisie-annonce results page |
| 2. Parse listings | `retrieve_details.py` | Extracts offer type, property type, governorate, city, address, surface (m²), price (TND), description and date with regex |
| 3. Orchestrate | `main.py` | Runs steps 1 and 2 over the results page |
| 4. Tayara | `tayara/tayara.py` | Selenium scraper looping over all 24 governorates and their delegations |
| 5. Analyse | `data visualization.ipynb` | Offer and property type distribution, top cities, price histogram, surface vs price, price heatmap, map by governorate (`TN-gouvernorats.geojson`) |

`results1.json` contains about **1,970 scraped listings** used by the notebook.

## Run

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python main.py                 # tunisie-annonce scraper
python tayara/tayara.py        # tayara scraper (needs Chrome + chromedriver)
jupyter notebook "data visualization.ipynb"
```

## Known limitations

- Parsing relies on the sites' HTML layout and breaks if they change it.
- Some records in `results1.json` have shifted fields (for example, the surface ending up in the address) when a listing omits a field. Validating each field would fix this.
- Please respect the sites' terms of use and rate limits when scraping.
