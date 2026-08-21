# 🌍 **Global Terrorism Database - Pattern Analysis**

## Data Science Project (using Power BI for Analysis)

This project analyses global terrorism data from the Global Terrorism Database (GTD) to identify temporal, geographical, and categorical patterns in terrorist attacks. The data was cleaned and transformed using Python, further analysed using clustering techniques, and visualised through an interactive Power BI dashboard.

![Global Terrorism Analysis Dashboard](./images/Dashboard.png)
---
## About Global Terrorism Database (GTD)

* About: More than 200,000 terrorist attacks.
* Geography: Worldwide
* Time period: 1970-2020. (except 1993)
* Variables: >100 variables on location, tactics, perpetrators, targets, and outcomes.
* Source: National Consortium for the Study of Terrorism and Responses to Terrorism (START), University of Maryland. (2018). The Global Terrorism Database (GTD).
* Dataset: Downloaded from official [START](https://www.start.umd.edu/gtd-download) website.
* GTD Codeboook: Contains important details on data collection methodology, definitions, and coding schema.
* [Link to main website](http://www.start.umd.edu/using-gtd) and [tools](http://www.start.umd.edu/data-tools/GTD).
* Licence: Use for non-commercial research & analysis
* Don't share the raw CSV file publicly .


## Skills:
* Python
* Pandas
* NumPy
* Scikit-learn
* Power BI
* Power Query
* Data Cleaning & Feature Engineering
* Exploratory Data Analysis
* Clustering / Unsupervised Learning (K-Means Clustering)

# Project Structure
```text
global-terrorism-analysis/
├── images/                 # Images for README.md
│   ├── Dashboard.png
|
├── data/                      
│   ├── raw/                   # The original, messy GTD dataset (ignored by git)
|   |   └──gtd_core_features.csv
|   |
│   └── processed/             # The 'processed_gtd_for_powerbi.csv' goes here
|       ├──processed_gtd_for_powerbi.csv
|       └──final_gtd_clustered_for_powerbi.csv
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
# Prerequisites:
* Any coder editor (e.g.: VS Code)
* Git
* Power BI
* Python


# How to Use the Project
## Setup:
* Download the project from https://github.com/shivdt/global-terrorism-analysis onto your system by running the following command:
```bash
git clone https://github.com/shivdt/global-terrorism-analysis
cd global-terrorism-analysis
```
## Use Cases
### 1) Only for Analysis

* Go to `global-terrorism-analysis` > `dashboards` > `GTD_Analysis_Dashboard.pbix` and double click on the .pbix file.
* If the map is not visible and `Map and filled map visuals are disabled` error is displayed do the following:
    - Go to `File` > `Options and Settings` > `Options` > `Security` 
    - Under the `Map and Filled Map Visuals`, check the box for `Use Map and Filled Map Visuals`
    - Restart your Power BI

### 2) For Building your own Dashboard:
* Use the `final_gtd_clustered_for_powerbi.csv` in ./data/processed folder.
* Open Power BI, chose `Get Data from Other Sources`
* A window pop-up appears. Select `Text/CSV`, and hit `Connect` button.
* In the windows directory window that pops-up, navigate to the `global-terrorism-analysis` folder and choose the `final_gtd_clustered_for_powerbi.csv` in the ./data/processed folder.
* Once your csv file is connected, a prompt will open, select UTF-8 as File Origin, and click `Transform Data` (if you want to make some changes to the data types and alter other parameters using Power Query), else click `Load`.
* Now you can proceed with doing the analysis and creating dashboards.

### 3) From Scratch and Altering the Feature Space
* Go to https://www.start.umd.edu/gtd-download
* Enter you details, read the licence agreement and click `Submit` button
* You will receive an email from `	GTD Download <infostart@umd.edu>`, providing the link to the database and codebook.
* Download GTD Codebook (data description) and the Full GTD Dataset (in .xlsx) format.
* Put the database in 
```text
├── data/                      
│   ├── raw/                   
|   |   └──GTD_database.xlsx
...
```
* Now you can use and manipulate the code given in the `./notebooks` folder, and proceed further. 



