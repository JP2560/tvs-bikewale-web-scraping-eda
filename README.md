# TVS Bikes Market Analysis: BikeWale Web Scraping & EDA

A web scraping and exploratory data analysis project that collects TVS bike data from [BikeWale](https://www.bikewale.com/tvs-bikes/), cleans it with Pandas and regex, and turns it into market insights on price, engine size, mileage, ratings and fuel type.

**Author:** Jayakrishna Pediredla | [LinkedIn](https://www.linkedin.com/in/jayakrishna-pediredla-0a0361252/)

## Project summary

| Stage | Result |
|---|---|
| Bike URLs visited | 97 |
| Raw records collected | 59 (17 fields each) |
| Clean bikes analysed | 36 |

## Workflow

1. **Collect:** `requests` with browser-style headers and random 1-2 second delays; `BeautifulSoup` finds bike links and reads the JSON-LD data on each page.
2. **Clean:** remove review pages (5) and records with zero or missing price (18); fix 3 bikes whose min price was above max; clean text with regex; add `Average_Price`, `Price_Range` and `Power_Weight_Ratio`.
3. **Analyse:** univariate, bivariate and multivariate EDA with Matplotlib and Seaborn.
4. **Present:** findings and recommendations in the slide deck.

## Key findings

- Average prices run from ₹44,405 (Star City) to ₹4,50,000 (Tangent RR); median ₹97,490, mean ₹1,27,803.
- Petrol dominates: 30 of the 32 bikes with a recorded fuel type.
- Engine size drives price: correlation of 0.97 with average price (27 bikes with both values).
- Ratings are uniformly high: 3.6 to 5.0, average 4.40.
- Mileage falls as price rises (correlation -0.81); commuter bikes reach 67-86 kmpl.

These are observations about the 36 scraped bikes, not the whole TVS market. Some models have missing specs or ratings, and some entries may be discontinued or upcoming.

## Repository structure

```
.
├── README.md
├── requirements.txt
├── notebooks/TVS_Bikes.ipynb
├── data/
│   ├── TVS_Bikes_Raw.csv
│   └── TVS_Bikes_Cleaned.csv
└── presentation/TVS_Bikes_Web_Scraping_Project_PPT.pptx
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/TVS_Bikes.ipynb
```

The notebook was written in Google Colab. If you run it locally, skip the `google.colab` download cell and point the `pd.read_csv` path to `data/TVS_Bikes_Cleaned.csv`.

## Tech stack

Python, Requests, BeautifulSoup, re, json, Pandas, Matplotlib, Seaborn

## Disclaimer

Built for learning. Data is collected from public pages at a low request rate. Check BikeWale's terms of use and robots.txt before scraping more, and do not use the data commercially.
