# 🚶 Dublin Commercial Footfall & Retail Site Analytics

An automated data analytics pipeline processing pedestrian footfall traffic across major Dublin retail corridors (Grafton Street, Henry Street, O'Connell Street, College Green) to assist commercial real estate decision-making and store operations.

## 📌 Business Problem & Impact
Commercial retailers in Dublin require accurate pedestrian traffic data to determine optimal store opening hours, allocate staffing, and evaluate prime retail location leasing costs.

* **Primary Retail Peak:** Grafton Street and Henry Street lead pedestrian volume, peaking between **13:00 and 17:00**.
* **Operational Insight:** Weekend footfall surges by **~40%** relative to weekday averages across prime shopping districts.

## 📊 Tech Stack
* **Language:** Python 3
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
* **Tools:** Ubuntu Linux, JupyterLab, Git, GitHub

## 📁 Repository Structure
```
.
├── 02_Dublin_Footfall_Analysis.ipynb  # Main Python Pipeline & Notebook
├── dublin_footfall_raw.csv            # Hourly Pedestrian Sensor Data
├── dublin_location_summary.csv        # Summary Metrics Export
├── dublin_footfall_chart.png          # High-Res Footfall Visualization
└── README.md                          # Project Documentation
```

## 🚀 How to Run Locally
1. Clone the repository: `git clone git@github.com:sudo-khan/dublin-footfall-commercial-analytics.git`
2. Change directory: `cd dublin-footfall-commercial-analytics`
3. Activate environment: `source env/bin/activate`
4. Launch JupyterLab: `jupyter lab`


