# Regime-Aware ML Surrogate and Inverse Design Framework for E-Glass/PDMS Random UD Composites

This repository contains the implementation code for a regime-aware machine learning surrogate and inverse design framework for E-glass/PDMS random unidirectional composites under multi-load finite element analysis conditions.

The proposed framework uses Ansys-generated design points to model the relationship between composite design parameters and mechanical responses. It combines regime detection, surrogate modeling, explainable AI, cross-validation, multi-seed stability analysis, and Bayesian inverse design to support computational materials design.

## Overview

The framework includes:

- Data loading from Ansys FEA design points
- Regime detection using K-Means clustering
- Exploratory data analysis and response visualization
- Gaussian Process diagnostic analysis
- Regime-aware surrogate modeling
- Multi-output prediction of stress and strain
- Multi-seed stability analysis
- 10-fold cross-validation
- SHAP-based explainability
- Residual analysis
- Bayesian inverse design using Gaussian-process optimization
- Automatic generation of figures and result files for manuscript writing

## Prerequisites

Hardware: Any local machine or Google Colab  
GPU: Not required  
Internet Connection: Required for installing dependencies  
Storage: At least 2–5 GB free space  
Python: Python 3.9 or higher recommended  

## Required Dataset

The code requires the following Excel file:

```text
DATA_SET_CompositeML.xlsx
````

The Excel file should be uploaded to the Colab working directory:

```text
/content/DATA_SET_CompositeML.xlsx
```

The code reads data from the sheet:

```text
Design Points
```

The expected columns include the design variables and FEA responses used for:

* Fiber volume fraction
* Misalignment angle
* Fiber diameter
* Von Mises stress
* Elastic strain

## Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/Zferdus/Regime-Aware-Composite-ML.git
cd Regime-Aware-Composite-ML
```

### Step 2: Install Dependencies

The required packages can be installed using:

```bash
pip install -r requirements.txt
```

Or directly inside Google Colab:

```python
!pip install -q xgboost shap scikit-optimize
```

## Repository Structure

```text
Regime-Aware-Composite-ML/
│
├── SPISCON2026_FINAL.ipynb
├── README.md
├── requirements.txt
└── DATA_SET_CompositeML.xlsx
```

Optional output folder generated after running the code:

```text
results/
├── fig1_distributions.png
├── fig2_regime_structure.png
├── fig3_scatter_pearson.png
├── fig4_heatmap.png
├── fig5_pred_vs_actual.png
├── fig6_model_comparison.png
├── fig7_multiseed.png
├── fig8_shap_importance.png
├── fig9_shap_beeswarm.png
├── fig10_cv_boxplot.png
├── fig11_residuals.png
├── fig12_inverse_params.png
├── fig13_inverse_parity.png
└── all_results.json
```

## How to Run

### Google Colab

1. Open the notebook:

```text
SPISCON2026_FINAL.ipynb
```

2. Upload the dataset:

```text
DATA_SET_CompositeML.xlsx
```

3. Run all cells sequentially.

The code will automatically create a results folder:

```text
/content/results
```

All figures and numerical results will be saved there.

### Local Machine

Run the Python script or notebook after placing the dataset in the correct directory.

```bash
python SPISCON2026_FINAL.py
```

## Methodology Pipeline

The complete computational pipeline follows these steps:

1. Load Ansys FEA design-point dataset.
2. Extract input and output variables.
3. Detect stress regimes using K-Means clustering.
4. Perform exploratory data analysis.
5. Test Gaussian Process suitability.
6. Split the dataset using regime-stratified train-test splitting.
7. Train multiple surrogate models:

   * Random Forest
   * XGBoost
   * Multi-Layer Perceptron
   * Gradient Boosting
8. Evaluate stress and strain prediction performance.
9. Run multi-seed stability analysis.
10. Perform SHAP explainability analysis.
11. Conduct 10-fold cross-validation.
12. Analyze residual distributions.
13. Perform inverse design using Bayesian optimization.
14. Save final figures and results.

## Output Files

After running the full pipeline, the following outputs are generated:

* Design parameter and response distribution plots
* Regime structure visualization
* Pearson correlation scatter plots
* Heatmaps of stress and strain responses
* Predicted vs. actual performance plots
* Model comparison figures
* Multi-seed stability plots
* SHAP feature importance plots
* SHAP beeswarm plots
* 10-fold CV boxplots
* Residual analysis plots
* Inverse design parameter plots
* Inverse design validation plots
* Final `all_results.json` file for manuscript writing

## Main Results File

The most important output file is:

```text
all_results.json
```

This file stores:

* Dataset summary
* Regime analysis
* Pearson correlations
* Gaussian Process diagnostic results
* Multi-seed surrogate performance
* Best model information
* SHAP importance values
* 10-fold CV results
* Inverse design results

This file can be used directly for manuscript result writing and table preparation.

## Notes

* The dataset is generated from Ansys FEA simulations.
* The framework uses only real Ansys design points.
* Gaussian Process augmentation is tested but not used when it performs poorly on the multi-regime response surface.
* K-Means is used to identify load-response regimes.
* SHAP analysis is used to interpret feature importance.
* Inverse design is performed using Bayesian optimization.

## Troubleshooting

### Dataset Not Found

Make sure the dataset is uploaded with the exact name:

```text
DATA_SET_CompositeML.xlsx
```

and placed in:

```text
/content/
```

### Missing Python Packages

Install the required packages:

```bash
pip install xgboost shap scikit-optimize
```

### Excel Sheet Error

Make sure the Excel file contains the sheet:

```text
Design Points
```

### Memory Issue

Run the code in Google Colab or reduce the number of optimization calls in the inverse design section.

### Figure Not Saving

Check whether the results folder exists:

```python
os.makedirs("/content/results", exist_ok=True)
```

## Contributing

Future researchers can modify this repository by adding new surrogate models, testing other composite materials, increasing the FEA design space, adding uncertainty quantification, or improving the inverse design search strategy.

If you use this repository for research purposes, please cite the associated paper or this repository.

