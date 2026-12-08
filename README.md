# Optical Microring Resonator Q-Factor Prediction

A machine learning project investigating the prediction of optical microring resonator quality factor (Q-factor) directly from resonator geometry.

Developed at Florida International University as a Machine Learning in Electrical and Computer Engineering final project (Fall 2026).

## Project Overview

This project evaluates the potential of machine learning as a surrogate model for photonic device design exploration.

Linear Regression and Random Forest models were compared to investigate linear and nonlinear relationships between resonator geometry and Q-factor.

## Dataset

The dataset contains 4,718 numerically simulated optical microring resonators.

### Input Features

- Waveguide width (µm)
- Waveguide height (µm)
- Ring radius (µm)
- Coupling gap (µm)

**Target variable:** Q-factor

Optical properties directly related to Q-factor were excluded from the predictors to prevent target leakage.

**Dataset source:** [Valencia-Garzon et al. (2025)](https://www.mdpi.com/2306-5729/10/1/3)

## Methodology

- Exploratory data analysis and feature correlation
- Data validation and preprocessing
- 80/20 train-test split
- Linear Regression and Random Forest regression
- Residual analysis
- Five-fold grouped cross-validation
- Hyperparameter tuning using GridSearchCV

## Results

| Model | Test R² | Test RMSE | Grouped CV R² |
| --- | ---: | ---: | ---: |
| Linear Regression | 0.7873 | 17,044.60 | 0.7906 |
| Random Forest | 0.9985 | 1,417.85 | 0.9913 |
| Tuned Random Forest | 0.9985 | 1,416.77 | 0.9913 |

### Key Findings

- Random Forest reduced RMSE by approximately 91.7% compared to Linear Regression.
- Grouped cross-validation demonstrated strong predictive performance on unseen geometric combinations within the simulated design space.
- Hyperparameter tuning provided minimal performance improvement.

The tuned model's cross-validation score was used for hyperparameter selection and is not an independent evaluation.

## Limitations and Future Work

- The dataset consists of simulated rather than experimentally measured devices.
- Generalization outside the simulated parameter ranges remains unverified.
- Future work could validate model predictions against fabricated microring resonators.

## Technologies

- Python
- NumPy
- pandas
- Matplotlib
- scikit-learn
- Jupyter Notebook

## How to Run

1. Clone or download this repository.
2. Obtain the dataset from the original publication.
3. Place the CSV at `data/Data set Microresonator Optical.csv`.
4. Install the required Python packages:

   ```bash
   pip install numpy pandas matplotlib scikit-learn jupyter
   ```

5. Open the Jupyter notebook and run all cells.

## Project Status

Completed — December 2026

**Author:** Alberto Andino

Electrical Engineering | Florida International University
