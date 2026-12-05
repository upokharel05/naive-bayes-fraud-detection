# Investigating the Effects of Feature Dependence on Naive Bayes Fraud Detection

## Overview

This project investigates how feature dependence affects the classification performance and probability estimates of Naive Bayes in financial fraud detection. The project is inspired by I. Rish's 2001 research paper, *An Empirical Study of the Naive Bayes Classifier*.

## Dataset

We use the BankSim dataset, which contains 594,643 synthetic financial transactions, including 7,200 fraudulent transactions.

Dataset: https://www.kaggle.com/datasets/ealaxi/banksim1

## Models

- Categorical Naive Bayes
- Logistic Regression
- Random Forest

## Experiments

Merchant category and binned transaction amount are duplicated to investigate how increasing feature redundancy affects classification performance and probability estimation.

Models are evaluated using precision, recall, F1-score, average precision, log loss, Brier score, and calibration curves.

## Setup

Install the required dependencies:

`pip install -r requirements.txt`

Open the Jupyter Notebook:

`jupyter notebook`

Open `ProjectTest_revised.ipynb` and run all cells. The dataset will be downloaded automatically using KaggleHub.

## Key Findings

Naive Bayes demonstrated greater sensitivity to redundant features than Logistic Regression and Random Forest. Adjusting the classification threshold recovered most or all of the baseline F1-score, despite substantial deterioration in probability estimates.

## Team Members

- Caitlin Neil
- Utkarsha Pokharel
- Cesar Melgarejo

## University

University of California, Davis
