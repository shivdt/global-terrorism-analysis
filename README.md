```text
global-terrorism-analysis/
├── images/                 # Images for README.md
│   ├── 01_data_cleaning_and_filtering.ipynb
├── data/                      
│   ├── raw/                   # The original, messy GTD dataset (ignored by git)
│   └── processed/             # The 'processed_gtd_for_powerbi.csv' goes here
│
├── notebooks/                 # Where practical coding happens
│   ├── 01_data_cleaning_and_filtering.ipynb
│   └── 02_clustering_analysis.ipynb
│
├── dashboards/                
│   └── GTD_Analysis_Dashboard.pbix  # Final Power BI project file
│
├── .gitignore                 # Intentionally did not ignore csv files
├── README.md                  # Explain how to open the Power BI file
└── requirements.txt           # pandas, numpy, scikit-learn
```

