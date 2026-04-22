## DS3000 Battery Analyzer

The DS3000 Battery Analyzer is a machine learning project focused on understanding how inverter load, current draw, and thermal behavior interact in an electric racing context. It is designed to help teams detect overheating risk earlier, forecast how battery and power demand affect temperature, and support safer, more efficient power-delivery decisions.

This repository combines data engineering, exploratory analysis, predictive modeling, and a lightweight control concept into one workflow. The result is a practical analytics pipeline that can support both race-team decision-making and broader research into battery efficiency, thermal stress, and electric powertrain behavior.

### Western Formula Racing Connection

This project is framed around the operating challenges faced in Formula SAE-style electric racing, with a specific connection to Western Formula Racing. In that environment, battery performance, inverter temperature, and power delivery are tightly linked:

- aggressive current demand can improve performance but increase thermal stress
- overheating can reduce reliability, consistency, and safe operating margins
- smarter prediction can help teams decide when to push, when to derate, and how to preserve system health

The goal is not just to classify whether the system is hot right now, but to anticipate when operating conditions are moving toward a risky thermal state. That makes the project relevant to race engineering, telemetry review, and future live warning systems for electric vehicle development at Western.

### Research Collaboration Focus

This project also supports a research-oriented collaboration around understanding battery efficiency and powertrain behavior under load. The broader research value comes from using telemetry to study:

- how current draw correlates with inverter and hotspot temperature changes
- how electrical load indicators can predict short-horizon thermal rise
- how control recommendations can reduce overheating risk while maintaining useful performance
- how data-driven models can inform more energy-aware and thermally aware operating strategies

In that sense, the repository is both a course project and a foundation for continued collaborative work between student engineering, analytics, and research efforts interested in EV battery efficiency and thermal management.

### What The Project Aims To Offer

The repository is structured to offer an end-to-end workflow rather than a single model:

- a reproducible telemetry ingestion and cleaning pipeline
- 1 Hz merged datasets built from inverter temperatures, DC voltage/current, phase currents, and optional speed signals
- exploratory analysis for sensor quality, label design, and operating-pattern review
- baseline classification and regression models
- advanced gradient-boosted models for overheat-risk prediction and short-horizon temperature forecasting
- inference scripts that generate predictions from saved models
- a control heuristic that converts predicted risk into advisory derating actions
- QA scripts, plots, reports, and documentation for validation and handoff

### Core Use Cases

The current system is intended to support several practical use cases:

1. **Early warning for overheating**
   Identify seconds where inverter temperatures are approaching unsafe operating regions.
2. **Temperature forecasting**
   Predict future hotspot temperature change from current electrical behavior.
3. **Operational decision support**
   Recommend mild, moderate, or strong derates when model outputs indicate rising risk.
4. **Telemetry-driven research**
   Use model outputs and engineered features to better understand efficiency and thermal behavior.
5. **Future live-data integration**
   Provide a foundation for a real-time or near-real-time monitoring loop for race or test environments.

### Repository Layout

- `src/data_loading.py` - CSV ingestion utilities with BOM handling, unit stripping, and canonical column naming
- `src/aggregation.py` - timestamp parsing and 1 Hz aggregation helpers
- `src/labels.py` - target generation for overheat classification and temperature-delta forecasting
- `src/scripts/data/`
  - `merge_inverter_data.py` - builds a unified per-second dataset from raw telemetry
  - `qa_merged_data.py` - validates row counts, ranges, and missingness
  - `validate_data_loading.py` - checks ingestion and aggregation against the current raw files
- `src/scripts/training/`
  - `train_logreg_baseline.py` - trains the logistic regression overheating baseline
  - `train_ridge_baseline.py` - trains the ridge regression delta-temperature baseline
  - `train_boosted_models.py` - trains advanced gradient-boosted classifier and regressor models
- `src/scripts/inference/`
  - `predict_overheat.py` - baseline classification inference
  - `predict_delta.py` - baseline regression inference
  - `predict_boosted.py` - advanced-model inference
- `src/scripts/control/apply_control_heuristic.py` - converts predictions into suggested derating actions
- `src/scripts/qa/`
  - `check_advanced_metrics.py` - validates advanced-model metric thresholds
  - `generate_advanced_plots.py` - exports advanced-model QA visualizations
  - `validate_control_actions.py` - checks the behavior of control recommendations
- `src/notebooks/`
  - `01_eda_template.ipynb` - exploratory analysis and sensor review
  - `02_baseline_modeling.ipynb` - baseline modeling workflow
  - `03_advanced_modeling.ipynb` - advanced modeling and control analysis
- `models/` - persisted baseline and advanced model artifacts
- `predictions/` - generated inference outputs and control-action CSVs
- `metrics/` - saved evaluation metrics for baseline and advanced models
- `docs/` - reports, plots, and supporting project documentation
- `tests/` - unit tests for the Python data pipeline

### Modeling Scope

The project currently supports two main prediction tasks:

- **Classification**
  Predict whether the system is entering an overheating-risk state.
- **Regression**
  Predict the future temperature rise over a short forecast horizon.

Together, these outputs support a simple control layer that translates model predictions into advisory actions such as no derate, moderate derate, or strong derate.

### Current Deliverables

- cleaned and merged telemetry dataset generation
- overheating labels and short-horizon temperature targets
- logistic regression and ridge regression baselines
- gradient-boosted classifier and regressor
- saved model artifacts under `models/`
- prediction outputs under `predictions/`
- evaluation metrics under `metrics/`
- control recommendations written to `predictions/advanced/control_actions.csv`
- supporting reports in `docs/advanced_modeling_and_control.md`, `docs/final_report.md`, and related documentation

### Quick Start

1. Activate the existing virtual environment and expose the project on `PYTHONPATH`:

```bash
source venv/bin/activate
export PYTHONPATH=.
```

2. Build the merged dataset and baseline models:

```bash
make baseline
```

3. Run tests:

```bash
make test
```

4. Train advanced models:

```bash
make advanced
```

5. Run advanced QA, control validation, and plot export:

```bash
make advanced_qa
```

6. Generate inference outputs and control recommendations:

```bash
make infer
```

### Why This Project Matters

For Western Formula Racing, this project demonstrates how telemetry and machine learning can be used to move from reactive monitoring to predictive decision support. For collaborators interested in battery efficiency research, it provides a concrete framework for studying how electrical demand translates into heat, risk, and controllable operating tradeoffs.

The project is therefore positioned as both:

- a practical engineering tool for electric race-vehicle analysis
- a research platform for deeper study of thermal efficiency, power management, and intelligent control

### References In This Repo

- [DESIGN.md](/Users/omarramadan/Desktop/Western_Stuff/2025-26/SE3000%20-%20Intro%20to%20Machine%20Learning/GroupProject/DS3000-Battery-Analyzer/DESIGN.md)
- [docs/final_report.md](/Users/omarramadan/Desktop/Western_Stuff/2025-26/SE3000%20-%20Intro%20to%20Machine%20Learning/GroupProject/DS3000-Battery-Analyzer/docs/final_report.md)
- [docs/advanced_modeling_and_control.md](/Users/omarramadan/Desktop/Western_Stuff/2025-26/SE3000%20-%20Intro%20to%20Machine%20Learning/GroupProject/DS3000-Battery-Analyzer/docs/advanced_modeling_and_control.md)
- [docs/data_dictionary.md](/Users/omarramadan/Desktop/Western_Stuff/2025-26/SE3000%20-%20Intro%20to%20Machine%20Learning/GroupProject/DS3000-Battery-Analyzer/docs/data_dictionary.md)
