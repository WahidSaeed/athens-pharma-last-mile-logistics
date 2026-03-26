# Athens Pharma Last-Mile Logistics: Predictive Analytics

This repository contains a machine learning pipeline developed to predict travel times for pharmaceutical deliveries in Athens, Greece. The project addresses the challenges of urban "last-mile" logistics by accounting for stochastic traffic conditions.

[Link to HTML Notebook](https://wahidsaeed.github.io/athens-pharma-last-mile-logistics/pharma_last_mile.html)

## Project Overview
* **Objective:** Predict travel times across 78 pharmacy locations using multi-output regression.
* **Problem Statement:** Reliable delivery windows are critical for pharmaceutical supply chains where delays impact clinical operations.
* **Methodology:** Comparison of Linear Regression and Ensemble methods (Random Forest, Gradient Boosting) on a 9-day operational dataset.

## Key Results
* **Best Model:** Optimized Random Forest (tuned via GridSearchCV).
* **Performance:** Achieved an **R² score of 0.81** and a **Mean Absolute Error (MAE) of 3.58 minutes**.
* **Feature Importance:** Distance was the primary driver, but package weight and volume provided essential non-linear insights for traffic resilience.

## Repository Structure
* `pharma_last_mile.ipynb`: Full end-to-end pipeline (EDA, Preprocessing, Modeling, Evaluation).
* `pharma_last_mile.html`: Exported report for academic submission.
* `Appendix/`: Detailed hyperparameter tables and model limitations.

## Data Source
Dataset provided by Vrani et al. (2025), "Delivering Data: A Real-World Dataset for Last-Mile Delivery Optimization," Zenodo. DOI: [10.5281/zenodo.15672291](https://doi.org/10.5281/zenodo.15672291).
