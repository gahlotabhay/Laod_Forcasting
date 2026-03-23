# Short-Term Behaviour-Aware EV Charging Demand Forecasting

This project implements a modular ML agent system that forecasts short-term EV charging demand using behaviour-aware feature engineering (intensity, utilization, demand stress) plus temporal lag/rolling features.

## Quick start

1. Install dependencies + the package (editable):
   ```bash
   pip install -r requirements.txt
    pip install -e .
   ```
2. Generate synthetic data and run training + model comparison:
   ```bash
   python -m ev_charging_agent.cli train --data synthetic
   ```
   To also forecast the next `N` steps (realtime-style), add `--horizon N`, e.g.:
   ```bash
   python -m ev_charging_agent.cli train --data synthetic --horizon 12
   ```

## Data format

The agent expects a tabular dataset with at least:

- `timestamp` (datetime-like or ISO string)
- `charging_load` (target)
- `charging_duration` (numeric)
- `charging_power` (numeric)
- `fleet_size` (numeric)
- `total_travel_distance` (numeric)
- `grid_demand` (numeric)
- `temperature` (numeric)
- `price` (numeric)

Optional:
- categorical features (e.g., `region`, `station_id`) to be auto-encoded.

## Outputs

After training, the agent writes:

- `outputs/metrics_comparison.csv`
- `outputs/predictions_best.csv`
- `outputs/actual_vs_predicted_<model>.png`
- `outputs/error_distribution_<model>.png`
- `outputs/feature_importance_<model>.png` (for models that expose feature importance, e.g. RF/XGBoost)
- `outputs/future_predictions.csv` (only when you use `--horizon` or `predict`)

Logs are written to `logs/agent.log`.

