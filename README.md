# MAISE-DF-Explainable-Phishing-Detection
Implementation and experimental evaluation of the Multi-Layered AI-Driven Social Engineering Defense Framework (MAISE-DF), featuring AI-based phishing email detection, behavioral analysis, adaptive risk scoring, and SHAP-based explainability.
# Multi-Layered AI-Driven Social Engineering Defense Framework (MAISE-DF)

### An Explainable, Context-Aware Approach to Phishing Email Detection

[![Research](https://img.shields.io/badge/Research-Cybersecurity-blue)](https://github.com/)
[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)](https://www.python.org/)
[![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--learn-orange)](https://scikit-learn.org/)
[![Explainable AI](https://img.shields.io/badge/Explainable%20AI-SHAP-green)](https://shap.readthedocs.io/)

## 1. Project Overview

Social engineering attacks continue to pose significant cybersecurity challenges, particularly as phishing techniques become increasingly sophisticated and adaptive.

This research presents the **Multi-Layered AI-Driven Social Engineering Defense Framework (MAISE-DF)**, an explainable and context-aware approach designed to support adaptive cybersecurity protection.

The framework integrates artificial intelligence-based threat detection, human behavioral indicators, adaptive risk assessment, verification-related signals, and user awareness concepts.

This implementation focuses on the experimental evaluation of selected MAISE-DF components for phishing email detection.

The study investigates whether combining phishing detection probabilities with behavioral indicators and verification-warning signals can improve classification performance and security-related decision-making.

## 2. Research Objectives

The main objectives are to:

- Develop an AI-based approach for phishing email detection.
- Extract linguistic indicators associated with social engineering techniques.
- Investigate the contribution of behavioral analysis to phishing detection.
- Develop a fixed and adaptive risk scoring mechanism.
- Evaluate the contribution of different MAISE-DF components.
- Apply SHAP to explain model predictions.
- Examine classification performance and computational efficiency.

## 3. Proposed MAISE-DF Framework

The proposed framework consists of five conceptual layers:

| Layer | Component | Purpose |
|---|---|---|
| Layer 1 | AI Threat Detection | Identify potentially malicious phishing emails. |
| Layer 2 | Human Behavioral Analysis | Examine linguistic indicators associated with social engineering. |
| Layer 3 | Adaptive Risk Scoring and Decision Engine (ARSDE) | Combine detection and contextual signals to estimate risk. |
| Layer 4 | Verification and Authentication | Represent verification-related warning signals. |
| Layer 5 | User Awareness and Training | Support user education and awareness against social engineering. |

**Experimental scope:** The current implementation evaluates email-based threat detection, seven linguistic behavioral indicators, a textual verification-warning proxy, fixed and adaptive risk scoring, and SHAP explanations. The complete five-layer framework is a broader conceptual architecture; not every layer has been experimentally implemented.

## 4. System Architecture

The experimental workflow follows this general process:

1. Phishing email dataset acquisition.
2. Data cleaning and preprocessing.
3. TF-IDF feature extraction.
4. Logistic Regression phishing classification.
5. Linguistic behavioral indicator extraction.
6. Verification-warning proxy calculation.
7. Fixed and adaptive ARSDE risk scoring.
8. Model comparison and performance evaluation.
9. SHAP-based model explainability.
10. Final research evaluation.

## 5. Dataset

The study uses the publicly available Phishing Email Dataset hosted on Hugging Face.

**Dataset source:**  
https://huggingface.co/datasets/zefang-liu/phishing-email-dataset

**Pinned dataset revision:**

`34085a032c123ca237f314a01a67909cdea35e34`

### Dataset preparation

| Description | Number of records |
|---|---:|
| Original records | 18,650 |
| Missing records removed | 16 |
| Whitespace-only records removed | 3 |
| Exact duplicates removed | 1,117 |
| Final cleaned dataset | 17,514 |

### Class distribution

| Class | Records |
|---|---:|
| Safe emails | 10,977 |
| Phishing emails | 6,537 |
| **Total** | **17,514** |

### Data splitting

The cleaned dataset was divided using stratified sampling with random seed 42.

| Subset | Records |
|---|---:|
| Training | 12,259 |
| Validation | 2,627 |
| Testing | 2,628 |
| **Total** | **17,514** |

The TF-IDF vectorizer was fitted using training data only. Validation data was used for parameter selection, while the test set was reserved for final evaluation.

## 6. Methodology

### 6.1 AI-Based Phishing Detection

The baseline detection model uses:

- TF-IDF feature extraction.
- Unigrams and bigrams.
- Maximum of 10,000 features.
- Logistic Regression classification.
- Balanced class weights.
- A baseline classification threshold of 0.50.

### 6.2 Human Behavioral Analysis

Seven linguistic indicators were extracted:

1. Urgency
2. Fear and threats
3. Authority impersonation
4. Secrecy
5. Credential requests
6. Financial pressure
7. Suspicious links

These indicators are calculated using keyword and pattern-based extraction methods.

They represent linguistic proxies associated with social engineering rather than verified psychological states.

### 6.3 Verification-Warning Proxy

A textual verification-warning signal (VAₑ) was developed using ten predefined warning patterns.

The signal represents verification-related language found in email content. It does not perform actual sender authentication or verify SPF, DKIM, DMARC, or MFA.

### 6.4 Adaptive Risk Scoring and Decision Engine

The risk score is calculated as:

\[
R_e=w_1(PD)+w_2(BA)+w_3(VA_e)
\]

Where:

- \(PD\) = phishing detection probability.
- \(BA\) = behavioral analysis score.
- \(VA_e\) = textual verification-warning proxy.
- \(w_1,w_2,w_3\) = component weights.

Two approaches were evaluated:

- Fixed ARSDE: predefined component weights.
- Adaptive ARSDE: weights and threshold selected using validation data.

## 7. Experimental Configurations

Five configurations were evaluated:

| ID | Configuration | Description |
|---|---|---|
| M1 | PD Only | TF-IDF and Logistic Regression baseline. |
| M2 | PD + BA | Detection probability combined with behavioral analysis. |
| M3 | PD + VAₑ | Detection probability combined with verification-warning signals. |
| M4 | Fixed ARSDE | Risk scoring using fixed weights. |
| M5 | Adaptive ARSDE | Risk scoring using validation-selected weights and threshold. |

All configurations were evaluated on the same held-out test set.

## 8. Experimental Results

### 8.1 Overall Model Performance

| Configuration | Accuracy | Precision | Phishing Recall | Macro F1 |
|---|---:|---:|---:|---:|
| PD Only | 98.36% | 96.81% | 98.88% | 98.26% |
| PD + BA | 98.29% | 97.18% | 98.27% | 98.17% |
| PD + VAₑ | **98.48%** | 97.29% | 98.67% | **98.38%** |
| Fixed ARSDE | 98.33% | **97.37%** | 98.17% | 98.21% |
| Adaptive ARSDE | 98.40% | 97.19% | 98.57% | 98.30% |

### 8.2 Key Findings

- PD + VAₑ achieved the highest accuracy and macro F1-score.
- PD Only achieved the highest phishing recall.
- Fixed ARSDE achieved the highest precision.
- PD + VAₑ produced the lowest total number of classification errors.
- Behavioral analysis alone did not improve the baseline performance in this experiment.
- Adaptive risk scoring demonstrated competitive performance but did not outperform every other configuration.

These results indicate that the contribution of additional contextual signals depends on the component and evaluation metric.

### 8.3 Explainable AI

SHAP (SHapley Additive exPlanations) was used to examine the contribution of input features to model predictions.

The explainability analysis included:

- Global feature importance.
- Phishing-associated features.
- Safe-email-associated features.
- Local explanations for individual predictions.

The analysis helps interpret the features influencing the Logistic Regression classifier. SHAP explanations indicate model associations, not causal relationships.

## 9. Computational Efficiency

The recorded computational results for the baseline Logistic Regression model were:

| Metric | Result |
|---|---:|
| Number of TF-IDF features | 10,000 |
| Model parameters | 9,537 |
| Model size | 0.07714
