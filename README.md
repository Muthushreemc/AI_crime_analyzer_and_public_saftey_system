# 🚔 AI Crime Analyzer & Public Safety System

A complete end-to-end Smart City security system that analyzes crime data,
detects hotspots, simulates CCTV alerts, predicts crime severity using ML,
and optimizes police patrol routes — all in an interactive Streamlit dashboard.

---

## 📁 Project Structure

```
crime_ai_system/
│
├── data/
│   └── crime_data.csv          ← Los Angeles crime dataset (56 records)
│
├── app.py                      ← Main Streamlit dashboard (UI + all tabs)
├── model.py                    ← Random Forest ML model (train + predict)
├── utils.py                    ← Data loading, cleaning, hotspot detection
├── route_optimizer.py          ← Nearest-Neighbour patrol route algorithm
├── requirements.txt            ← Python dependencies
└── README.md                   ← This file
```

---

## ⚙️ How to Run in VS Code

### Step 1 — Open the project folder
```
File → Open Folder → select crime_ai_system/
```

### Step 2 — Create a virtual environment (recommended)
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Mac / Linux
source venv/bin/activate
```

### Step 3 — Install dependencies
```bash
pip install -r requirements.txt
```

### Step 4 — Run the dashboard
```bash
streamlit run app.py
```

The app will open automatically at **http://localhost:8501**

---

## 🔬 Module Explanations

### `utils.py` — Data Processing
- `load_data()` → reads the CSV into a DataFrame
- `clean_data()` → drops nulls, renames columns, adds severity scores (1/2/3),
  extracts hour-of-day, assigns CCTV zone labels
- `get_hotspots()` → groups by zone and ranks by total severity score
- `encode_features()` → converts crime names to integer codes for ML

### `model.py` — Machine Learning
- `train_model()` → trains a Random Forest Classifier on 80% of the data
- `predict_severity()` → takes lat/lon + crime_code + hour → returns severity label
- `get_feature_importances()` → shows which features matter most

### `route_optimizer.py` — Patrol Route
- `_haversine()` → calculates real-world km distance between GPS points
- `build_graph()` → builds a NetworkX graph of hotspot zones
- `nearest_neighbour_route()` → greedy TSP heuristic: always go to closest next stop
- `get_optimized_patrol()` → high-level function called by the dashboard

### `app.py` — Streamlit Dashboard
| Tab | Feature |
|-----|---------|
| 🗺️ Crime Map | Folium map with colour-coded markers (red=high, green=low) |
| 🔥 Hotspots | Table + bar chart of top crime zones |
| 🎥 CCTV Alerts | Simulated real-time alert feed |
| 🤖 Predict Severity | Form → ML prediction with probability chart |
| 🚓 Patrol Route | Route optimizer map with leg-by-leg distances |

---

## 🤖 ML Model Details

| Property | Value |
|----------|-------|
| Algorithm | Random Forest Classifier |
| Features | latitude, longitude, crime_code, hour |
| Target | severity (1=Low, 2=Medium, 3=High) |
| Train/Test | 80% / 20% |
| Accuracy | ~83% |
| Trees | 100 |

---

## 🎤 Viva Explanation Guide

**Q: What problem does this system solve?**
A: Traditional crime analysis is manual and reactive. This system automates
hotspot detection, severity prediction, and patrol planning — helping police
respond proactively rather than reactively.

**Q: Why Random Forest?**
A: Random Forest is an ensemble method that combines multiple decision trees,
making it robust to small datasets and resistant to overfitting. It also
provides feature importance scores, which improves explainability.

**Q: How does route optimisation work?**
A: We use the Nearest-Neighbour heuristic, which is a greedy approximation
of the Travelling Salesman Problem. Starting from the most dangerous zone,
we always visit the closest unvisited hotspot next, then return to base.

**Q: How are severity levels assigned?**
A: Based on domain knowledge of LAPD crime classifications. Violent crimes
(homicide, rape, robbery) are severity 3; weapon and assault crimes are 2;
property/minor crimes are 1.

**Q: What is CCTV simulation?**
A: In this project it's a software module that generates realistic alert
messages. In a real deployment it would consume RTSP streams from IP cameras
and run computer-vision models to detect anomalies.

**Q: How would you scale this for a real city?**
A: Replace CSV with a live database (PostgreSQL), add streaming ingestion
(Kafka), upgrade ML to an online learning model, and deploy to Kubernetes
with a real-time map (WebSocket + Mapbox).
