
# Diabetic Retinopathy Detection Using Deep Learning

## Project Overview

This project investigates the use of deep learning techniques for automated diabetic retinopathy (DR) detection and severity grading from retinal fundus images.

The research focuses on developing and evaluating individual deep learning models and ensemble approaches to improve classification performance across five diabetic retinopathy severity classes.

## Research Objectives

- Develop deep learning models for five-class diabetic retinopathy classification.
- Investigate the impact of data augmentation and class imbalance handling.
- Compare the performance of different deep learning architectures.
- Evaluate ensemble learning approaches.
- Apply explainability techniques to examine model predictions.
- Use statistical testing to compare model performance.

## Datasets

The research uses images from five publicly available retinal fundus datasets:

- EyePACS
- DDR
- APTOS 2019
- Messidor-2
- IDRiD

The datasets were harmonised to support a five-class diabetic retinopathy classification task.

**Note:** The original datasets are not included in this repository. Please obtain them from their respective official sources and follow their usage and licensing conditions.

## Models and Techniques

The project investigates the following architectures:

- ResNet50
- EfficientNet-B3
- Vision Transformer (ViT-Small/16)

Additional techniques include:

- Focal Loss
- Class-weighted sampling
- Differential learning rates
- Test-time augmentation
- Probability averaging
- Logistic Regression stacking
- Grad-CAM explainability
- McNemar's statistical test

## Project Results

The research evaluates models using classification and statistical performance measures, including:

- Macro AUC
- Macro F1-score
- Quadratic Weighted Kappa
- Confusion matrices
- Statistical significance testing

The reported results and visualisations are available in the `results` folder.

## Repository Structure

```text
Diabetic-Retinopathy-Detection-Deep-Learning/
│
├── README.md
├── requirements.txt
├── notebooks/
│   └── [Project notebooks]
│
└── results/
    └── [Graphs, evaluation results and visualisations]
```

*Update the structure above to match the actual files in this repository.*

## Installation

Clone the repository:

```bash
git clone https://github.com/sidramasoodahmed-hub/Diabetic-Retinopathy-Detection-Deep-Learning.git
```

Move into the project directory:

```bash
cd Diabetic-Retinopathy-Detection-Deep-Learning
```

Install the required packages:

```bash
pip install -r requirements.txt
```

## Running the Project

1. Download the required datasets from their original sources.
2. Configure the dataset paths in the relevant notebook or scripts.
3. Install the dependencies.
4. Open the project notebooks using Jupyter Notebook or JupyterLab.
5. Run the notebook cells in the required order.

## Research Context

This project was undertaken as part of an MS Data Science research thesis at FAST-NUCES (2025–2026).

**Research Title:** Diabetic Retinopathy Detection Using Deep Learning: Multi-Datasets with Augmentation, Ensemble, and Statistical Rigor.

## Author

GitHub: https://github.com/sidramasoodahmed-hub

---

This repository is intended for academic and research purposes. Model predictions should not be considered a substitute for professional medical diagnosis.
