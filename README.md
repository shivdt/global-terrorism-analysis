```text
global-terrorism-analysis/
├── data/                      
│   ├── raw/                   # The original, messy GTD dataset (ignored by git)
│   └── processed/             # The 'processed_gtd_for_powerbi.csv' goes here
│
├── notebooks/                 # Where your practical coding happens
│   ├── 01_data_cleaning_and_filtering.ipynb
│   └── 02_clustering_analysis.ipynb
│
├── dashboards/                
│   └── GTD_Analysis_Dashboard.pbix  # Your final Power BI project file
│
├── .gitignore                 # Make sure to ignore raw data so you don't break GitHub!
├── README.md                  # Explain how to open the Power BI file
└── requirements.txt           # pandas, numpy, scikit-learn
```

