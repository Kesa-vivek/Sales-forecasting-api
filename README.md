# 📊 DataMetrics Pro: Enterprise Time Series Forecasting

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.9%2B-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100.0-green)

DataMetrics Pro is a production-ready, end-to-end Machine Learning pipeline and Analytics Platform designed to forecast short-term regional sales trajectories using historical data.

The system autonomously:
- **Trains** multiple classical and deep-learning forecasting algorithms.
- **Benchmarks** model performance using strict statistical evaluation metrics.
- **Promotes** the optimal predictive model independently for each state.
- **Serves** real-time predictive insights via a scalable RESTful API.
- **Visualizes** complex data trajectories through a premium, interactive dashboard.

---

## 🎯 Problem Statement
The objective of this system is to accurately forecast the next 8 weeks of sales for each regional state while strictly handling:
- **Data Integrity**: Managing missing values and inconsistent datetime indexing.
- **Pattern Recognition**: Capturing underlying trend trajectories and complex seasonality.
- **Validation Strictness**: Preventing data leakage during training.
- **Scalability**: Exposing predictions seamlessly via a high-performance REST API.

---

## 🚀 Key Architectural Highlights

- **Automated Algorithm Selection**: The pipeline dynamically trains **ARIMA**, **Facebook Prophet**, **XGBoost**, and **LSTM**. It evaluates RMSE, MAE, and MAPE, and autonomously promotes the highest-performing model to production.
- **Enterprise SaaS Dashboard**: A beautiful, responsive frontend featuring dynamic Chart.js visualizations, real-time metric tracking, and an AI-generated natural language insight summary.
- **FastAPI Inference Engine**: A high-performance REST API serving on-demand 8-week predictive forecasts and metric aggregations.

---

## 📁 Project Structure

```text
time-series-forecasting-api/
│
├── data/
│   └── forecasting_data.xlsx
│
├── models/
│   ├── <state>.pkl
│   └── summary.json
│
├── src/
│   ├── data_loader.py
│   ├── preprocessing.py
│   ├── feature_engineering.py
│   ├── train.py
│   └── predict.py
│
├── api/
│   └── main.py
│
├── frontend/
│   └── index.html
│
├── train_runner.py
├── visualize_runner.py
├── requirements.txt
└── README.md
```

---

## 🛠️ Data Processing & Feature Engineering

### Robust Preprocessing
The ingestion pipeline ensures strict data quality before model training:
- Automatically detects and sanitizes dataset columns.
- Converts and normalizes date columns to strict datetime formatting.
- Sorts data chronologically to maintain temporal integrity.
- Interpolates missing historical values to prevent algorithm crashing.
- Resamples data to a strict weekly frequency.

### Feature Extraction
To assist XGBoost and LSTM in understanding temporal dynamics, the system engineers advanced features:
- **Lag Features**: `lag_1` (t-1), `lag_7` (t-7), `lag_30` (t-30)
- **Rolling Volatility**: `rolling_mean_7`, `rolling_std_7`
- **Temporal Markers**: `day_of_week`, `month`, `week_of_year`, `is_weekend`, `is_holiday`
- **Long-Term Trend**: A continuous trend index to capture macro-level trajectories.

---

## 🔬 Model Training & Evaluation

### Train / Validation Split
To ensure strict scientific validity, the pipeline utilizes a chronological split (no random sampling):
- The oldest **80%** of the historical timeline is used strictly for model training.
- The remaining **20%** of the recent data acts as an unseen validation set to completely prevent data leakage.

### Supported Algorithms
1. **ARIMA / SARIMA** (Classical Statistical)
2. **Facebook Prophet** (Additive Regression)
3. **XGBoost** (Gradient Boosted Trees with recursive lag features)
4. **LSTM** (Deep Learning Sequential Model)

### Evaluation Metrics
Performance is gauged using:
- **MAE** (Mean Absolute Error)
- **MAPE** (Mean Absolute Percentage Error)
- **RMSE** (Root Mean Squared Error)

*The algorithm achieving the lowest RMSE on the 20% validation set is serialized as the deployment model for that specific state.*

---

## 💻 Installation & Setup

### 1. Environment Setup
Clone the repository and install the dependencies in a virtual environment:
```bash
git clone https://github.com/Kesa-vivek/Sales-forecasting-api.git
cd Sales-forecasting-api
python -m venv .venv

# Windows: .\.venv\Scripts\activate
# Mac/Linux: source .venv/bin/activate

pip install -r requirements.txt
```

### 2. Execute the Training Pipeline
Run the autonomous training engine. The system will save the winning serialized binaries to the `/models` directory alongside a comprehensive `summary.json` containing the true evaluation metrics.
```bash
python train_runner.py
```

### 3. Launch the API & Access Dashboard
Start the FastAPI server:
```bash
uvicorn api.main:app --reload
```
Once the server is running, simply open `frontend/index.html` in your web browser.

---

## 📡 API Documentation

### `GET /health`
Validates backend availability.
```json
{ "status": "ok" }
```

### `POST /predict`
Generates an 8-week forecast and returns comprehensive ML validation metrics.

**Payload:** 
```json
{"state": "California"}
```

**Response:**
```json
{
  "state": "California",
  "model": "LSTM",
  "forecast": [
    875410240,
    876099392,
    876630720,
    877049344,
    877386240,
    877664320,
    877899520,
    878103040
  ],
  "metrics": {
    "rmse": 28916892.54,
    "trend": 0.30,
    "avg_sales": 877030352
  },
  "comparisons": [
    {
      "name": "ARIMA",
      "rmse": 39108283.88,
      "mae": 34195111.59,
      "mape": 4.13,
      "is_best": false
    },
    {
      "name": "PROPHET",
      "rmse": 199121996.63,
      "mae": 193351137.63,
      "mape": 23.33,
      "is_best": false
    },
    {
      "name": "XGBOOST",
      "rmse": 49052782.61,
      "mae": 43471970.51,
      "mape": 5.15,
      "is_best": false
    },
    {
      "name": "LSTM",
      "rmse": 28916892.54,
      "mae": 23326443.41,
      "mape": 2.81,
      "is_best": true
    }
  ]
}
```

---

## 🛡️ Error Handling
To ensure enterprise-grade stability, the FastAPI engine includes:
- **State Validation**: Rejects unsupported or missing state inputs gracefully.
- **Model Fallbacks**: Handles scenarios where a specific predictive model fails to serialize.
- **JSON Integrity**: Validates all incoming payloads using strictly typed data models.

---

## 🎨 User Interface (Frontend)
The predictive engine is fully integrated with a production-grade UI:
- **Search-based Input**: Sleek autocomplete and searchable dropdown for state selection.
- **Dynamic Asynchronous Loading**: Seamless state loading from backend APIs without page reloads.
- **Interactive Visualization**: Smooth cubic-interpolated forecasting charts utilizing gradient fills.
- **Data-Driven KPIs**: Displays the promoted model alongside its exact evaluation metrics (RMSE, MAE).

---

## 📦 Requirements & Dependencies
Core packages required to run the pipeline:
- `pandas`, `numpy` (Data Processing)
- `statsmodels`, `prophet`, `xgboost`, `tensorflow` (Machine Learning)
- `scikit-learn` (Evaluation Metrics & Scaling)
- `fastapi`, `uvicorn` (REST API Server)
- `joblib` (Model Serialization)

---

## 🌟 Key Highlights
- **End-to-End ML Pipeline**: From raw data ingestion to production API serving.
- **Multiple Model Comparison**: Benchmarks classical statistics vs. modern Deep Learning.
- **Automated Model Selection**: Eliminates human bias in algorithm promotion.
- **Production-Ready API**: Clean, asynchronous, and scalable REST architecture.
- **Interactive UI Dashboard**: Premium, aesthetically modern visualization frontend.

---

## 🚀 Future Improvements
- **Hyperparameter Tuning**: Implement automated Grid Search (GridSearchCV) for XGBoost and LSTM.
- **Cloud Deployment**: Containerize the architecture using Docker and deploy via AWS/GCP.
- **Real-Time Forecasting**: Connect the pipeline to a live database for continuous retraining.
- **Advanced Dashboard UI**: Add PDF export capabilities and multi-state comparative visualizations.

---

## 👨‍💻 Author
**Kesa Vivek**  
*Lead Architect & Data Scientist*
