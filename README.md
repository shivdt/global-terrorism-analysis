# 🌍 Global Terrorism Database - Pattern Analysis

## Data Science Project (using Power BI for Analysis)

This project analyses global terrorism data from the Global Terrorism Database (GTD) to identify temporal, geographical, and categorical patterns in terrorist attacks. The data was cleaned and transformed using Python, further analysed using clustering techniques, and visualised through an interactive Power BI dashboard.

![Global Terrorism Analysis Dashboard](./images/Dashboard.png)

---

## About Global Terrorism Database (GTD)

* **About:** More than 200,000 terrorist attacks.
* **Geography:** Worldwide.
* **Time Period:** 1970–2020 (except 1993).
* **Variables:** >100 variables on location, tactics, perpetrators, targets, and outcomes.
* **Source:** National Consortium for the Study of Terrorism and Responses to Terrorism (START), University of Maryland. (2018). The Global Terrorism Database (GTD).
* **Dataset:** Downloaded from official [START](https://www.start.umd.edu/gtd-download) website.
* **GTD Codebook:** Contains important details on data collection methodology, definitions, and coding schema.
* **Links:** [Main Website](http://www.start.umd.edu/using-gtd) | [Data Tools](http://www.start.umd.edu/data-tools/GTD).
* **Licence:** Use for non-commercial research & analysis.
* *Note: Do not share the raw CSV file publicly.*

---

## Skills Demonstrated
* Python (Pandas, NumPy, Scikit-learn)
* Power BI & Power Query
* Data Cleaning & Feature Engineering
* Exploratory Data Analysis (EDA)
* Unsupervised Machine Learning (K-Means Clustering)

---

## Project Structure
```text
global-terrorism-analysis/
├── images/                  # Images for README.md
│   └── Dashboard.png
│
├── data/                      
│   ├── raw/                 # The original, messy GTD dataset (ignored by git)
│   │   └── gtd_core_features.csv
│   │
│   └── processed/           # Processed datasets
│       ├── processed_gtd_for_powerbi.csv
│       └── final_gtd_clustered_for_powerbi.csv
│
├── notebooks/               # Where practical coding happens
│   ├── 01_data_cleaning_and_filtering.ipynb
│   └── 02_clustering_analysis.ipynb
│
├── dashboards/                
│   └── GTD_Analysis_Dashboard.pbix  # Final Power BI project file
│
├── .gitignore               # Ignores large raw data files
├── README.md                # Project documentation
└── requirements.txt         # pandas, numpy, scikit-learn

```

---

## Prerequisites

* Any Code Editor (e.g., VS Code)
* Git
* Power BI Desktop
* Python 3.x

---

## How to Use the Project

### Setup

Clone the repository to your local machine:

```bash
git clone [https://github.com/shivdt/global-terrorism-analysis](https://github.com/shivdt/global-terrorism-analysis)
cd global-terrorism-analysis

```

### Use Cases

#### 1) Only for Analysis

* Navigate to `dashboards/GTD_Analysis_Dashboard.pbix` and open the file in Power BI Desktop.
* If the map is not visible and a `Map and filled map visuals are disabled` error appears:
1. Go to **File > Options and Settings > Options > Security**.
2. Under **Map and Filled Map Visuals**, check **Use Map and Filled Map Visuals**.
3. Restart Power BI Desktop.



#### 2) For Building Your Own Dashboard

* Use `data/processed/final_gtd_clustered_for_powerbi.csv`.
* Open Power BI Desktop and select **Get Data > Text/CSV**.
* Navigate to `data/processed/final_gtd_clustered_for_powerbi.csv` and click **Connect**.
* In the preview prompt, ensure **File Origin** is set to **65001: Unicode (UTF-8)**.
* Click **Transform Data** to inspect data types in Power Query, or click **Load** to start building visuals.

#### 3) Running from Scratch & Modifying Features

1. Visit the [START GTD Download Page](https://www.start.umd.edu/gtd-download).
2. Request and download the full dataset (`.xlsx`) and codebook.
3. Place the file into `data/raw/GTD_database.xlsx`.
4. Run `00_xlsx_to_csv_conversion.ipynb` to convert the massive .xlsx file into lighter csv format.
5. Run `notebooks/01_data_cleaning_and_filtering.ipynb` to clean and engineer features.
6. Run `notebooks/02_clustering_analysis.ipynb` to generate the K-Means cluster profiles.
