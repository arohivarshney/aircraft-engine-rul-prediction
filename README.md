# Aircraft Engine Remaining Useful Life (RUL) Prediction

### Predictive Maintenance Using LSTM and Deep Learning

An aircraft engine does not fail overnight. Its components gradually degrade over time. Predicting when an engine may require maintenance can help prevent unexpected failures and improve operational efficiency.

This project develops a machine learning and deep learning workflow to estimate the **Remaining Useful Life (RUL)** of aircraft turbofan engines using multivariate sensor data from NASA's C-MAPSS dataset.

## Quick Links

- [Jupyter Notebook](Aircraft_Engine_RUL_LSTM_v2.ipynb)
- [Experimental Results and Visualisations](results/README.md)
- [Dataset Information](data/README.md)

## Project Overview

The objective is to predict how many operational cycles an aircraft engine has remaining before failure.

The project explores multiple regression and sequence-learning approaches, compares their performance, and investigates uncertainty estimation, domain adaptation and model explainability.

## Dataset

**NASA C-MAPSS (Commercial Modular Aero-Propulsion System Simulation)**

The dataset contains simulated turbofan engine degradation data across four subsets:

- FD001
- FD002
- FD003
- FD004

Each observation contains engine operating settings and 21 sensor measurements recorded over successive flight cycles.

The main model comparison focuses on FD001.

## Methodology

1. **Data Loading and Exploration:** Loading engine sensor data and analysing degradation patterns.
2. **Sensor Selection:** Selecting 14 informative sensors out of 21.
3. **RUL Labelling:** Calculating remaining useful life and applying a maximum cap of 125 cycles.
4. **Normalization:** Applying Min-Max scaling.
5. **Sliding Window Generation:** Creating sequences of 30 consecutive operating cycles.
6. **Model Training:** Training and comparing multiple machine learning and deep learning models.
7. **Evaluation:** Comparing predictions using multiple performance metrics.

## Models Implemented

| Model | Description |
|---|---|
| Linear Regression | Baseline regression model |
| Random Forest | Ensemble-based regression |
| Simple RNN | Recurrent neural network |
| Basic LSTM | Long Short-Term Memory network |
| Attention LSTM | LSTM with temporal attention mechanism |

## Model Performance

Reported results on the FD001 test set:

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Simple RNN | 10.97 | 14.84 | 0.873 |
| Attention LSTM | 11.46 | 15.20 | 0.866 |
| Basic LSTM | 12.00 | 15.89 | 0.854 |
| Linear Regression | 12.94 | 16.01 | 0.852 |
| Random Forest | 13.41 | 17.95 | 0.813 |

*Lower MAE and RMSE indicate better predictions. Higher R² indicates a better fit.*

The Simple RNN achieved the best MAE, RMSE and R², while the Basic LSTM achieved the lowest NASA score.

## Advanced Experiments

- **Monte Carlo Dropout:** Estimating prediction uncertainty through multiple stochastic forward passes.
- **Domain Adaptation:** Using Maximum Mean Discrepancy (MMD) to investigate adaptation from FD001 to FD002.
- **Explainable AI:** Analysing sensor importance using permutation importance.
- **Temporal Attention:** Investigating which time steps contribute most to RUL predictions.

## Results and Visualisations

The project includes visualisations covering:

- Training and validation loss
- Predicted vs actual RUL
- Sensor importance
- Attention weight visualisation
- Prediction uncertainty analysis
- Model performance comparisons

**[Explore all experimental results →](results/README.md)**

## Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)
- NASA Asymmetric Scoring Function
- Prediction Interval Coverage Probability (PICP)

## Technologies Used

- Python
- Google Colab
- TensorFlow / Keras
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- IPyWidgets

## Limitations

- The experiments use simulated NASA C-MAPSS data rather than real-world aircraft flight data.
- Prediction uncertainty intervals were found to be over-confident and require further calibration.
- Domain adaptation showed limited improvement across operating conditions.
- The project is an academic prototype and is not intended for real-world aviation maintenance decisions.

## Future Scope

- Improve uncertainty calibration.
- Explore more advanced deep learning architectures.
- Improve domain adaptation across different operating conditions.
- Investigate real-time prediction and deployment.
- Explore integration with practical predictive maintenance systems.

---

**Project Type:** Machine Learning | Deep Learning | Predictive Maintenance | Time-Series Forecasting

**Status:** Academic Project / Research Prototype
