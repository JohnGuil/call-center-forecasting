# Call Center Volume Forecasting

A time series forecasting system for predicting airline call center volume based on operational metrics.

## 📊 Dataset

**Time Period:** July 2023 - September 2025 (27 months)

**Features:**
- `Date` - Monthly timestamp
- `Volume Actuals` - Combined chat and voice call volume
- `#pax` - Number of passengers
- `#Canx` - Number of flight cancellations
- `#FltsOp` - Number of flight operations

## 🚀 Quick Start

### 1. Install Dependencies

```bash
# Create virtual environment (recommended)
python3 -m venv venv
source venv/bin/activate  # On macOS/Linux

# Install packages
pip install -r requirements.txt
```

### 2. Run Notebooks

Navigate to the `notebooks/` folder and run in order:

1. **01_data_exploration.ipynb** - Understand patterns, trends, and correlations
2. **02_feature_engineering.ipynb** - Create derived features for modeling
3. **03_forecasting_models.ipynb** - Train and compare multiple forecasting models
4. **04_forecast_future.ipynb** - Generate predictions for upcoming months

## 📁 Project Structure

```
call-center-forecasting/
├── data/
│   ├── raw/              # Original CSV data
│   └── processed/        # Cleaned and engineered features
├── notebooks/            # Jupyter notebooks for analysis
├── src/                  # Python modules for reusable code
├── models/               # Saved trained models
├── reports/              # Generated visualizations and reports
├── requirements.txt      # Python dependencies
└── README.md            # This file
```

## 🎯 Goals

1. **Forecast monthly call volume** for workforce planning
2. **Identify key drivers** of call volume (cancellations, passengers, operations)
3. **Detect seasonality** and trends
4. **Provide actionable insights** for resource allocation

## 📈 Models Implemented

- **Baseline** - Naive forecast using year-over-year comparison
- **SARIMA** - Seasonal ARIMA for statistical modeling
- **XGBoost** - Gradient boosting with engineered features
- **LightGBM** - Fast gradient boosting for efficient predictions
- **Ensemble** - Combined predictions for improved accuracy

## 💡 Business Use Cases

- **Workforce Planning** - Schedule agents based on predicted volume
- **Budget Forecasting** - Estimate operational costs
- **SLA Management** - Ensure adequate staffing for service levels
- **Trend Analysis** - Identify growth patterns and anomalies

## 📝 Next Steps

After running the notebooks:
1. Review model performance metrics (MAPE, RMSE)
2. Generate forecasts for Oct-Dec 2025
3. Set up automated retraining pipeline
4. Deploy model for production use

---

**Created:** October 2025  
**Purpose:** Airline Call Center Workforce Optimization
