# Exploratory Data Analysis (EDA) on a Cars Dataset

**AI Minor Project — Unlox Academy**  
**Author:** Varun D Sawalkar  
**Dataset:** [Car Features and MSRP (CooperUnion — Kaggle)](https://www.kaggle.com/datasets/CooperUnion/cardataset)

## Overview
This project performs a complete, reproducible Exploratory Data Analysis (EDA) on 11,914 real-world vehicle listings spanning 48 manufacturers and 28 model years (1990–2017). The workflow covers data quality auditing, domain-justified cleaning and imputation, descriptive statistics, univariate/bivariate/multivariate analysis, and eight visualizations across five chart types—without building a machine-learning model.

## Dataset Details
- **Dataset Name:** Car Features and MSRP (`data.csv`)
- **Verified Kaggle Link:** https://www.kaggle.com/datasets/CooperUnion/cardataset
- **File Size:** 1.41 MB
- **Raw Dimensions:** 11,914 rows × 16 columns (8 numerical, 8 categorical)
- **Cleaned Dimensions:** 11,199 rows × 19 columns (715 exact duplicates removed, 3,484 missing cells domain-imputed, 1 verified 354 MPG typo corrected, 3 engineered EDA features added)

## GitHub Repository Structure
```text
cars-eda-project/
├── Varun_D_Sawalkar_Cars_EDA_Project.ipynb   # Executed Jupyter Notebook (Submission File 1)
├── Varun_D_Sawalkar_Cars_EDA_Report.pdf      # Academic Project Report PDF (Submission File 2)
├── index.html                                # Vercel-ready interactive EDA dashboard
├── README.md                                 # Project documentation & setup guide
├── requirements.txt                          # Python dependencies
└── data/
    └── data.csv                              # Raw Kaggle dataset (download from Kaggle link)
```

## Key Findings
1. **Engine Performance Drives Price:** `Engine_HP` ($r = +0.66$) and `Engine_Cylinders` ($r = +0.54$) show the strongest positive linear correlations with MSRP, whereas Twitter-based `Popularity` shows near-zero correlation ($r = -0.05$).
2. **Strong Right-Skew in Pricing:** Mean MSRP (\$41,926) exceeds median MSRP (\$30,675) by 36.7% due to 960 IQR outliers (8.57%) reaching \$2,065,902 (Bugatti Veyron 16.4).
3. **Fuel & Transmission Tiers:** Premium Petrol vehicles carry a median MSRP of \$46,815 (+94.5% vs. Regular Petrol at \$24,070); Automated Manual gearboxes lead median price (\$43,550) over Automatic (\$33,000) and Manual (\$19,375).
4. **Two-Regime Temporal Pattern:** Pre-2001 listings contain 748 floor-censored entries at \$2,000; post-2001 median MSRP climbed 61.3% from \$22,768 (2001) to \$36,720 (2017).
5. **Electrification Breaks the Efficiency Trade-Off:** Combustion vehicles lose fuel economy as power rises ($r = -0.49$ between Highway MPG and HP), whereas Electric Vehicles (0.6% of fleet) deliver 99.6 mean highway MPGe at a \$36,285 median MSRP.

## How to Run Locally
1. Clone the repository and navigate into the folder:
   ```bash
   git clone https://github.com/<your-username>/cars-eda-project.git
   cd cars-eda-project
   ```
2. Install required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Launch the notebook:
   ```bash
   jupyter notebook Varun_D_Sawalkar_Cars_EDA_Project.ipynb
   ```
   *(The notebook automatically checks for `data.csv` locally and downloads `CooperUnion/cardataset` from Kaggle if absent.)*

## How to Run in Google Colab
1. Open [Google Colab](https://colab.research.google.com/).
2. Click **File → Upload notebook** and select `Varun_D_Sawalkar_Cars_EDA_Project.ipynb`.
3. Click **Runtime → Run all** (`Ctrl + F9`).
4. The data-loading cell automatically fetches `data.csv` from Kaggle's public dataset endpoint—or you may upload `data.csv` manually into the Colab Files sidebar before running.

## Deploying the Dashboard on Vercel
1. Push this repository (including `index.html`) to GitHub.
2. Go to [vercel.com](https://vercel.com), click **Add New → Project**, and import your GitHub repository.
3. Keep the Framework Preset as **Other** (static site) with root directory `./` and click **Deploy**.
4. Vercel serves `index.html` immediately as a live interactive EDA showcase.
