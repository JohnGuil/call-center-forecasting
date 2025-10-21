# Call Center Forecasting - Quick Start Guide

## 🚀 Getting Started

Follow these steps to start forecasting your call center volume:

### Step 1: Set Up Environment

```bash
# Navigate to the project directory
cd ~/call-center-forecasting

# Create a virtual environment
python3 -m venv venv

# Activate the virtual environment
source venv/bin/activate  # macOS/Linux

# Install dependencies
pip install -r requirements.txt
```

### Step 2: Verify Your Data

Your data is already loaded in `data/raw/call_center_data.csv` with:
- **27 months** of historical data (July 2023 - September 2025)
- **Columns:** Date, Volume, Passengers, Cancellations, Flight Operations

### Step 3: Run the Notebooks in Order

Open VS Code, navigate to the `notebooks/` folder, and run in sequence:

#### 📊 **Notebook 1: Data Exploration**
**File:** `01_data_exploration.ipynb`

**What it does:**
- Loads and cleans your data
- Analyzes trends and seasonality
- Shows correlations between call volume and operational metrics
- Generates visualization reports

**Output:**
- `data/processed/call_center_processed.csv`
- Various PNG charts in `reports/`

#### 🔧 **Notebook 2: Feature Engineering**
**File:** `02_feature_engineering.ipynb`

**What it does:**
- Creates lag features (previous months' values)
- Calculates rolling averages
- Generates rate metrics (calls per passenger, cancellation rates)
- Splits data into train/test sets

**Output:**
- `data/processed/features_complete.csv`
- `data/processed/train_data.csv`
- `data/processed/test_data.csv`

#### 🤖 **Notebook 3: Forecasting Models**
**File:** `03_forecasting_models.ipynb`

**What it does:**
- Trains 5 different forecasting models:
  - Baseline (naive forecast)
  - SARIMA (statistical)
  - XGBoost (machine learning)
  - LightGBM (gradient boosting)
  - Ensemble (combined)
- Compares model performance
- Identifies the best model

**Output:**
- Trained models saved in `models/`
- Performance comparison in `reports/model_comparison.csv`
- Prediction visualizations

**Expected Results:**
- MAPE typically between 5-15% for good models
- XGBoost, LightGBM, and Ensemble usually perform best

#### 🔮 **Notebook 4: Future Forecasts**
**File:** `04_future_forecasts.ipynb`

**What it does:**
- Generates predictions for next 6 months (Oct 2025 - Mar 2026)
- Creates workforce planning recommendations
- Estimates agent headcount requirements
- Exports forecasts to Excel

**Output:**
- `reports/future_forecasts.csv`
- `reports/future_forecasts.xlsx` (share with business teams!)
- Workforce planning charts

---

## 📋 Expected Timeline

- **Notebook 1:** ~5-10 minutes
- **Notebook 2:** ~3-5 minutes
- **Notebook 3:** ~10-15 minutes (Prophet and SARIMA can be slow)
- **Notebook 4:** ~5 minutes

**Total Time:** ~30-40 minutes for complete analysis

---

## 🎯 What You'll Get

### 1. **Data Insights**
- Historical trends and seasonality patterns
- Key drivers of call volume (cancellations have strong correlation!)
- Month-over-month and year-over-year comparisons

### 2. **Accurate Forecasts**
- Multiple model predictions with confidence intervals
- Model performance metrics (MAPE, RMSE, MAE)
- Best-performing model identified

### 3. **Actionable Recommendations**
- Monthly call volume predictions for Oct 2025 - Mar 2026
- Agent headcount requirements per month
- Peak period identification for planning

### 4. **Business-Ready Reports**
- Excel files for stakeholders
- Professional charts and visualizations
- Model comparison summaries

---

## 💡 Pro Tips

### For Better Predictions:
1. **Update regularly:** Re-run notebooks monthly as new data arrives
2. **Validate assumptions:** Check if operational metrics (pax, flights) align with business forecasts
3. **Monitor accuracy:** Track actual vs predicted to refine models
4. **Adjust features:** Add holiday flags, marketing campaign indicators, etc.

### Customization Options:
1. **Change forecast horizon:** Modify `FORECAST_MONTHS` in Notebook 4
2. **Adjust staffing ratios:** Update `CALLS_PER_AGENT_PER_DAY` for your operation
3. **Tune models:** Experiment with different parameters in Notebook 3
4. **Add features:** Include weather, economic indicators, or business events

---

## 🐛 Troubleshooting

### Issue: "Module not found" error
**Solution:** Make sure you activated the virtual environment and installed requirements
```bash
source venv/bin/activate
pip install -r requirements.txt
```

### Issue: Prophet installation fails
**Solution:** Prophet requires pystan. Install it separately:
```bash
pip install pystan==2.19.1.1
pip install prophet
```

### Issue: Plots not showing
**Solution:** Add this to the first cell:
```python
%matplotlib inline
```

### Issue: Memory error with XGBoost
**Solution:** Reduce `n_estimators` or `max_depth` in the XGBoost configuration

---

## 📞 Next Steps After First Run

1. **Review the reports folder** - Share visualizations with your team
2. **Check model performance** - Typically aim for MAPE < 10%
3. **Adjust operational assumptions** - Update future metrics based on business plans
4. **Set up automation** - Schedule monthly re-training
5. **Integrate with systems** - Export forecasts to workforce management tools

---

## 📚 Additional Resources

- **Prophet Documentation:** https://facebook.github.io/prophet/
- **XGBoost Documentation:** https://xgboost.readthedocs.io/
- **Time Series in Python:** https://www.statsmodels.org/stable/tsa.html

---

**Questions?** Review the README.md for more details or check inline documentation in the notebooks.

**Ready to start?** Open `notebooks/01_data_exploration.ipynb` and run it! 🚀
