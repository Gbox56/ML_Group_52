# PhishLens AI

Adaptive and Explainable Phishing Detection

CCS4340 Machine Learning | Group 52

## Group Members

| Name | Student ID | Model |
|---|---|---|
| Buddhisha Wijerathne | CIT-24-01-0118 | Logistic Regression |
| Gihan Rashmika | CIT-24-01-0119 | Random Forest |
| Dushan Anjula | CIT-24-01-0491 | Multilayer Perceptron |

## Project Overview

PhishLens AI aims to detect phishing websites using
URL and webpage features.

## Machine Learning Category

Supervised Learning - Binary Classification

- 0: Legitimate
- 1: Phishing

## Dataset

- Dataset: CompPhish V4
- Records: 15,358
- Features: 70
- Licence: CC BY 4.0
- Source: https://data.mendeley.com/datasets/fmbs4kp9wz/4

See [Dataset Documentation](data/README.md).

## Step Beyond

We investigate whether checking webpage features
only for uncertain URL predictions can reduce
false alarms while reducing unnecessary page checks.

## Setup

1. Download the original dataset from the source.
2. Download the shared split reference from `data/`.
3. Open the relevant notebook in Google Colab.
4. Install the required Python libraries.
5. Upload the required dataset files and run the notebook.

## Project Status

Dataset splitting is complete.
Model development and evaluation are in progress.
