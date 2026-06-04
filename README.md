
# 🎬 Rotten Tomatoes & IMDb Correlation Analysis - WIP
 
A data analysis project originally started during an industry placement, rebuilt here as an independent reproduction using only publicly available data from Kaggle. It explores how film ratings from **Rotten Tomatoes** (Tomatometer & Audience Score) and **IMDb** correlate with box office performance across three major English-speaking international territories: **United Kingdom & Ireland (UKI)**, **Australia & New Zealand (ANZ)**, and **Germany, Austria & Switzerland (GAS)**.
 
> ⚠️ **This repository is a public reproduction only.** It should not be used as a basis for, or cross-referenced with, any work derived from proprietary or confidential sources, which may be subject to confidentiality clauses or non-disclosure agreements. As a reproduction, methodology, figures, and findings may differ from or not accurately reflect the original work, and information presented may be incomplete, estimated, or inaccurate.

 ## 📌 Project Overview
  This project investigates whether critical or audience ratings are useful predictors of box office revenue, and how that relationship varies by territory, genre, and box office tier. Results are presented in a slide deck (`RT_IMDb_Correlation_Analysis.pptx`) and supported by Python scripts for data cleaning, merging, and statistical analysis.

  ## ⚠️ Disclaimer
  This material does not contain any confidential or proprietary information related to my work at NBCUniversal. All views expressed are my own and do not reflect the views of NBCUniversal, Universal Entertainment or its affiliates.
  All data and information presented have been sourced from publicly available materials. Any images included in this presentation are used for illustrative purposes only and remain the property of their respective copyright holders, including Universal Entertainment and its affiliated entities where applicable.

  All home entertainment revenue figures are **estimates only**, derived by applying a 10–20% ratio to reported theatrical box office. These are included for illustrative purposes and do not represent actual transactional, streaming, or physical sales data from any distributor or platform. Box office data is sourced from publicly available aggregators and may vary from official studio figures.
 
---
 
## Why These Three Territories?
 UKI, ANZ, and GAS were selected as the focus regions because they represent the largest English-speaking international film markets (or, in the case of GAS, among the highest Rotten Tomatoes user density outside the US), with large cinema-going audiences and strong Rotten Tomatoes user bases. Analysing these territories together allows for meaningful cross-market comparison while keeping the dataset consistent and the audience demographic relatively comparable.
 I hope to expand this further to include other regions including APAC and also look at other review sites such as Letterboxd or local platforms. 

---
 
## 📂 Dataset
 
**Primary dataset:** [Rotten Tomatoes Movies and Critic Reviews Dataset](https://www.kaggle.com/datasets/stefanoleone992/rotten-tomatoes-movies-and-critic-reviews-dataset) by Stefano Leone (Kaggle, 2020)
 
This public Kaggle dataset provides:
- RT Tomatometer scores
- RT Audience scores
- Film metadata (genre, release year, runtime, etc.)
- Critic review text and ratings
**Supplementary data sources:**
- **IMDb ratings** — sourced from [IMDb public datasets](https://www.imdb.com/interfaces/) (`imdb.com`)
- **Box office figures** — sourced from [Box Office Mojo](https://www.boxofficemojo.com/) and [The Numbers](https://www.the-numbers.com/)
Datasets were merged by film title and release year using Python.
 
---
 
## 🔧 Methodology
 
### Statistical Approach
 
- **Pearson Correlation Coefficient** — measures linear relationships between ratings and box office, with values ranging from −1 to +1
- Correlations are reported with r, R², p-value, and sample size (N)
- Significance threshold: p < 0.05
### Segmentation
 
- **Genre segmentation** — Action/Adventure, Animation, Child/Family, Comedy, Drama, Horror, Musical, Sci-Fi, Thriller, War, Documentary, and others
- **Box office tier segmentation** — films divided into Low, Medium, High, and Blockbuster brackets for within-tier correlation comparison
### Home Entertainment Revenue
 
Home entertainment (HE) revenue figures are **estimates only**. Industry-standard estimates place home entertainment revenue at approximately **10–20% of theatrical box office**, and this ratio has been applied throughout the analysis as an illustrative proxy. No proprietary or confidential transactional data was used. 
These figures should not be treated as actual revenue data.

Reasoning for using a figure of 10-20% of theatrical box office revenue: 
- For the 2024 Top 10 most profitable blockbusters, home entertainment averaged $126 million against an average box office of $864 million — that's roughly 15%, which sits in your range, but it's based on blockbusters only, not a general rule (Substack article by Will Harrison found: https://brandstofans.substack.com/p/blockbuster-movie-economics-101-and)
In 2022, total transactional home entertainment (VOD, disc, and digital sales) brought in about $6.3 billion across all films, per the Digital Entertainment Group — but that's a market-wide total, not a per-film ratio (Deadline article, 2023, found: https://deadline.com/2023/03/box-office-billions-studios-juggle-streaming-home-entertainment-1235273017/)
Note: The MPA's data covers the whole theatrical + home entertainment market, not per-film ratios.


HE revenue breakdowns referenced in the analysis include *estimated* contributions from:
- Premium Electronic Sell-Through (PEST)
- Premium Video On Demand (PVOD)
- Electronic Sell-Through (EST)
- Video On Demand (VOD / rental)
---
 The image of the slide of Methodology is not related to this project, it is just a scene from In the Mood for Love by Wong Kar-Wai. I included it just because it's my favourite film. 
## 📊 Key Findings
 
### Overall Correlation Strength
 
Ratings–box office correlations were **positive but generally weak** across all three territories:
 
| Territory | Metric | Correlation (r) | Strength |
|-----------|--------|-----------------|----------|
| UKI | Tomatometer | 0.181 | Weak |
| UKI | Audience Score | 0.209 | Weak |
| UKI | IMDb Rating | 0.269 | Weak |
| ANZ | Tomatometer | 0.039 | Weak |
| ANZ | Audience Score | 0.105 | Weak |
| ANZ | IMDb Rating | 0.154 | Weak |
| GAS | Tomatometer | 0.039 | Weak |
| GAS | Audience Score | 0.105 | Weak |
| GAS | IMDb Rating | 0.154 | Weak |
 
### Notable Patterns
 
- **Audience scores** consistently show slightly stronger correlation with revenue than Tomatometer (critic) scores across all three territories
- **IMDb ratings** tend to outperform both RT metrics as a box office predictor
- **Genre variability** is significant — Musical and Sci-Fi genres show notably higher correlation in some territories, while Animation and Comedy can show negative correlation
- **Higher-budget blockbusters** tend to have better average ratings across all metrics
- Outliers — driven by marketing spend, franchise strength, or unusual release conditions — frequently override the expected correlation pattern
---
 
## 📁 Repository Structure
 
```
.
├── data/
│   ├── raw/                  # Raw source files (RT Kaggle dataset, IMDb, BO Mojo)
│   └── processed/            # Cleaned and merged datasets per territory
├── scripts/
│   ├── data_cleaning.py      # Cleans and standardises raw data
│   ├── merge_datasets.py     # Merges RT, IMDb, and box office by title/year
│   ├── correlation_analysis.py  # Pearson correlation calculations
│   └── genre_tier_analysis.py  # Genre and BO tier segmentation
├── outputs/
│   └── RT_IMDb_Correlation_Analysis.pptx
├── README.md
└── requirements.txt
```
 
---
 
## 🚀 Getting Started
 
### Prerequisites
 
```bash
pip install -r requirements.txt
```
 
Key dependencies: `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`, `openpyxl`
 
### Running the Analysis
 
```bash
# 1. Clean raw data
python scripts/data_cleaning.py
 
# 2. Merge datasets
python scripts/merge_datasets.py
 
# 3. Run correlation analysis
python scripts/correlation_analysis.py
 
# 4. Run genre and tier segmentation
python scripts/genre_tier_analysis.py
```
 
---
 
## 📈 Going Forward
 
Planned extensions to this project:
 
- Expand to additional territories (Benelux, LatAm, APAC)
- Integrate **Letterboxd** ratings analysis, perhaps see if there's a difference between it being a mobile-first approach than websites like IMDb and Rotten Tomatoes
- Integrate **JustWatch** streaming popularity data
- Update dataset as new theatrical releases are added
- Deeper IMDb-specific analysis (vote count, rating distribution of audience vs. critics, further geographical filtering)
- Demographic breakdowns by audience segment: age, gender 
---
 
## 📖 Citations & Sources
- Harrison, W. (2025) *Blockbuster movie economics 101 (and what's changing)*. Brands To Fans on Substack. [https://brandstofans.substack.com/p/blockbuster-movie-economics-101-and]
- Hayes, D. (2023) *As Box Office Revenue Starts To Return, Billions Hang In The Balance As Studios Juggle Streaming With Traditional Sell-Thru And Rental Market*. Deadline. [https://deadline.com/2023/03/box-office-billions-studios-juggle-streaming-home-entertainment-1235273017/]
- Leone, S. (2020). *Rotten Tomatoes Movies and Critic Reviews Dataset*. Kaggle. [https://www.kaggle.com/datasets/stefanoleone992/rotten-tomatoes-movies-and-critic-reviews-dataset](https://www.kaggle.com/datasets/stefanoleone992/rotten-tomatoes-movies-and-critic-reviews-dataset)
- IMDb. *IMDb Non-Commercial Datasets*. [https://www.imdb.com/interfaces/](https://www.imdb.com/interfaces/)
- Box Office Mojo / IMDbPro. [https://www.boxofficemojo.com/](https://www.boxofficemojo.com/)
- The Numbers. [https://www.the-numbers.com/](https://www.the-numbers.com/)
---
---
 
## 📄 Licence
 
This project uses publicly available data. Please refer to the individual source licences for the Kaggle dataset, IMDb Non-Commercial Datasets terms, and Box Office Mojo usage terms before reproducing or redistributing data.
