# COVID Weather Project

This project analyzes the relationship between *COVID-19 trends* and *weather patterns* using Python.  
It uses data from the [Our World in Data](https://ourworldindata.org/) COVID-19 dataset and publicly available weather data.

The main goal is to explore whether environmental factors, such as temperature and humidity, have any visible correlation with COVID-19 cases and deaths.

---

## 📂 Repository Structure
covid_weather_project/
│
├── data/                    # Raw and processed datasets
│   ├── covid_enhanced_dataset.csv
│   └── covid_small_dataset.csv
│
├── figures/                 # Generated plots and visualizations
│   ├── covid_new_cases.png
│   ├── covid_new_deaths_facets.png
│   └── covid_new_deaths_facets-checkpoint.png
│
├── notebooks/               # Jupyter notebooks for analysis
│   ├── covid_trends.ipynb
│   └── covid_trends.html
│
└── README.md                # Project documentation
---

## 🚀 Features

- *Data Loading & Cleaning* – Prepares COVID-19 and weather datasets for analysis.
- *Trend Visualization* – Uses Matplotlib & Seaborn to plot time-series charts.
- *Faceted Plots* – Compares cases and deaths trends across multiple countries.
- *Export Options* – Saves plots as high-resolution PNG files for reports and presentations.
- *HTML Export* – Converts Jupyter notebooks into interactive HTML pages.

---

## 📊 Example Visualizations

| New Cases Over Time | New Deaths Over Time |
|---------------------|----------------------|
| ![New Cases](figures/covid_new_cases.png) | ![New Deaths](figures/covid_new_deaths_facets.png) |

---

## 🛠️ Installation & Setup

1. *Clone the Repository*
   ```bash
   git clone https://github.com/your-username/Covid_weather_project.git
   cd Covid_weather_project
2.	Install Required Packages
Make sure you have Python 3.x installed.
Install dependencies with:
pip install pandas matplotlib seaborn
3.   Run the Jupuyter Notebook 
jupyter notebook notebooks/covid_trends.ipynb
4.   Export Notebook to HTML 
jupyter nbconvert --to html notebooks/covid_trends.ipynb
📈 Data Sources
	•	Our World in Data – COVID-19 Dataset
	•	Weather data from open public APIs or datasets.

⸻

👨‍💻 Author

Syed Fahad
GitHub: @Syedfahad-ui
