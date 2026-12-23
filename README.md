# 🚶 Dublin Commercial Footfall & Retail Site Analytics

A data analytics pipeline processing hourly pedestrian footfall traffic across major Dublin retail corridors (Grafton Street, Henry Street, O'Connell Street, College Green) to support commercial real estate evaluation and store staffing decisions.

## Visualizations
![Dublin Footfall Chart](dublin_footfall_chart.png)

## Business Problem & Impact
Commercial retailers in Dublin require accurate pedestrian traffic insights to optimize store opening hours, allocate peak staffing, and benchmark prime retail corridor leasing costs.

* **Primary Retail Peak:** Grafton Street and Henry Street lead pedestrian volume, peaking between **13:00 and 17:00**.
* **Operational Insight:** Weekend footfall surges by **~40%** relative to weekday averages across prime shopping districts.

## Tech Stack
* **Language:** Python 3.10+ (Pandas, NumPy, Matplotlib, Seaborn)
* **Tools:** JupyterLab, Git, GitHub

## Repository Structure
```text
.
├── 2_Dublin_Footfall_Analysis.ipynb  # Main Python Pipeline & Notebook
├── dublin_footfall_raw.csv           # Hourly Pedestrian Sensor Dataset
├── dublin_location_summary.csv       # Summary Metrics Export
├── dublin_footfall_chart.png         # High-Res Footfall Visualization
├── requirements.txt
└── README.md
```

## How to Run Locally
```bash
git clone https://github.com/sudo-khan/dublin-footfall-commercial-analytics.git
cd dublin-footfall-commercial-analytics
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```
