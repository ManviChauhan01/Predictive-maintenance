# Predictive Maintenance – Remaining Useful Life (RUL) Prediction

A deep learning-based predictive maintenance application that estimates the **Remaining Useful Life (RUL)** of turbofan engines using historical sensor measurements from the NASA C-MAPSS dataset.

The project demonstrates how machine learning and time-series analysis can support condition monitoring, identify degradation patterns, and help anticipate equipment maintenance requirements.

## Project Overview

Unexpected equipment failure can lead to operational downtime and increased maintenance costs. Predictive maintenance uses historical and real-time equipment data to estimate potential failures before they occur.

This project uses sequential sensor measurements to predict the remaining useful life of turbofan engines. It includes data preprocessing, sensor analysis, trained deep learning models, and an interactive Streamlit application.

## Key Features

- **Sensor Data Analysis:** Examines engine operational settings and sensor measurements.
- **Sensor Selection:** Identifies and removes near-zero-variance sensors to reduce redundant information.
- **Time-Series Modelling:** Uses sequential sensor readings to capture engine degradation patterns.
- **Multiple Model Configurations:** Provides two trained models with different input window sizes.
- **RUL Prediction:** Estimates remaining useful life from uploaded engine sensor data.
- **Interactive Dashboard:** Provides a Streamlit interface for selecting models, uploading CSV files, and viewing predictions.

## Model Configurations

Two model configurations are provided:

| Configuration | Window Size | Prediction Horizon |
|---|---:|---:|
| Model 1 | 7 cycles | 1 |
| Model 2 | 30 cycles | 1 |

- **Model 1:** Uses the latest 7 operating cycles to capture short-term degradation patterns.
- **Model 2:** Uses the latest 30 operating cycles to capture longer-term degradation trends.

The application also displays evaluation metrics including MAE, MSE, RMSE, MAPE, and MASE.

## Technology Stack

- **Programming Language:** Python
- **Deep Learning:** TensorFlow, Keras
- **Data Processing:** NumPy, Pandas
- **Machine Learning:** Scikit-learn
- **Application Framework:** Streamlit
- **Visualization:** Plotly

## Dataset

The project uses the **NASA C-MAPSS (Commercial Modular Aero-Propulsion System Simulation)** turbofan engine degradation dataset.

The dataset contains multivariate time-series sensor measurements collected under different operating conditions.

Dataset reference:
[NASA C-MAPSS Dataset – Kaggle](https://www.kaggle.com/datasets/behrad3d/nasa-cmaps)

## Project Structure

```text
Predictive-maintenance/
│
├── Notebooks/          # Data exploration and modelling notebooks
├── assets/             # Images and visual assets
├── dataset/            # Engine sensor datasets
├── model/              # Trained deep learning models
├── scaler/             # Saved preprocessing scaler
├── utils/              # Data preprocessing and prediction utilities
│
├── app.py              # Streamlit application
├── requirements.txt    # Python dependencies
└── README.md           # Project documentation
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/ManviChauhan01/Predictive-maintenance.git
cd Predictive-maintenance
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
streamlit run app.py
```

The application will open in your browser. If it does not open automatically, visit:

```text
http://localhost:8501
```

## Using the Application

1. Launch the Streamlit application.
2. Select Model 1 or Model 2.
3. Upload a CSV file containing the required engine sensor measurements.
4. Ensure the uploaded data contains enough operating cycles for the selected model.
5. View the predicted Remaining Useful Life.

## Evaluation Metrics

The application reports the following model evaluation metrics:

- **MAE:** Mean Absolute Error
- **MSE:** Mean Squared Error
- **RMSE:** Root Mean Squared Error
- **MAPE:** Mean Absolute Percentage Error
- **MASE:** Mean Absolute Scaled Error

## Potential Applications

- Aircraft engine health monitoring
- Industrial equipment maintenance
- Predictive maintenance planning
- Machinery degradation analysis
- Condition-based maintenance systems

## Acknowledgements

- NASA for the C-MAPSS turbofan engine degradation dataset.
- Original project author, Anish Kumar: [GitHub Profile](https://github.com/yadavanish58).

This repository is a copy of an existing project. Original authorship and applicable licensing should be respected.

## Author

**Manvi Chauhan**

GitHub: [ManviChauhan01](https://github.com/ManviChauhan01)
