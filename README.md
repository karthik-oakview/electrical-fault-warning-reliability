# Electrical Fault Warning and AI Reliability

## Research Overview

This research investigates whether machine learning models can provide reliable electrical fault warnings when operating conditions differ from those encountered during training.

Conventional machine learning metrics, such as accuracy and AUROC, may not fully represent the reliability of electrical warning systems. Models with strong predictive performance may still miss warnings, generate false alarms, or produce unreliable predictions under unfamiliar operating conditions.

This study evaluates these challenges across four public electrical datasets and explores a reliability-aware approach to identifying potentially unreliable predictions.

## Conference Presentation

**Presented at IEEE IIPEM 2026**

Paper Title: Reliability-Aware Machine Learning for Early Electrical Fault Warning Under Cross-Condition Distribution Shifts

Primary Author: Karthik Arumugam

Authors: Karthik Arumugam and Rinkal Jain

Status: Presented at the conference; awaiting publication.

The IEEE Xplore link will be added once the paper becomes available.

## Research Question

Can AI provide reliable early electrical fault warnings when operating conditions change?

## Motivation

Electrical degradation and unexpected failures can affect equipment performance, reliability, and safety.

Although machine learning can identify patterns in electrical measurements, models trained under specific conditions may not perform reliably when introduced to unfamiliar electrical components or operating environments.

This research explores the gap between conventional predictive performance and practical warning reliability.

## Research Objectives

- Evaluate machine learning generalization under changing electrical conditions.
- Investigate missed warnings and false-warning behavior.
- Examine prediction confidence and probability reliability.
- Evaluate the effect of distribution shift on model performance.
- Develop a framework for identifying potentially unreliable predictions.
- Explore the feasibility of embedded machine learning inference.

## Datasets

Four publicly available electrical datasets were used as complementary research case studies.

| Dataset | Research Focus | Validation Approach |
|---|---|---|
| NASA Lithium-Ion Battery Aging | Pre-threshold battery degradation warning | Leave-One-Battery-Out |
| Leakage Current of Contaminated Insulators | Event-level warning reliability | Leave-One-Insulator-Out |
| Microchip / IEEE Arc Fault | Classification and probability reliability under changing conditions | Leave-One-Condition-Out |
| Partial Discharge | Classification generalization across voltage polarities | Cross-polarity transfer |

Each dataset was analyzed separately because the electrical systems, prediction tasks, labels, and experimental units differ.

The NASA and Leakage Current analyses investigate temporal warning behavior. The Microchip and Partial Discharge analyses investigate classification reliability and cross-condition generalization.

## Research Methodology

The research involved the following stages:

1. Data collection and preprocessing
2. Dataset-specific feature extraction
3. Prediction target construction
4. Machine learning model development
5. Physical-unit holdout validation
6. Prediction reliability evaluation
7. Controlled multi-model comparisons
8. Reliability-aware framework evaluation
9. Cross-dataset synthesis

Complete batteries, insulators, operating conditions, or voltage polarities were excluded from their corresponding training sets to evaluate generalization under unfamiliar conditions.

Preprocessing, calibration, and threshold selection were performed without using the outer test unit.

## Proposed Reliability-Aware Framework

### Reliability-Aware Electrical Warning Framework (RAEWF)

The proposed framework supplements machine learning predictions with an indication of their potential reliability.

It combines calibrated predictions from three machine learning models:

- Logistic Regression
- Random Forest
- Gradient Boosting

The framework evaluates two complementary reliability indicators:

- **Model Disagreement:** Differences among calibrated model predictions.
- **Input Distribution Shift:** Differences between input feature values and the training distribution.

When a reliability indicator exceeds its training-derived limit, the predicted electrical state is retained and accompanied by a low-confidence qualifier.

The objective is to identify predictions that may require additional caution rather than guarantee improved classification accuracy.

The framework was developed using the NASA Battery and Leakage Current datasets and evaluated on the Microchip Arc Fault and Partial Discharge datasets without further tuning of its final rules.

## Key Findings

- Strong predictive performance does not necessarily guarantee reliable electrical warnings.
- Machine learning performance can deteriorate under unfamiliar operating conditions.
- Conventional classification metrics may not fully capture missed warnings and false alarms.
- Consistent electrical feature relationships do not necessarily guarantee reliable cross-condition transfer.
- Reliability indicators can identify subsets of predictions associated with elevated error risk.
- The proposed framework did not consistently improve classification accuracy or outperform simpler uncertainty measures.

Detailed experimental results are presented in the associated conference manuscript.

## ESP32 Embedded Inference Validation

A limited embedded inference experiment was conducted using an ESP32 microcontroller.

An exported machine learning model was evaluated using prerecorded feature vectors, and its predictions were compared with the corresponding desktop model.

This experiment investigated the portability of machine learning inference to embedded hardware.

It did not involve live electrical measurements or demonstrate real-time electrical fault protection.

## Technologies and Research Tools

- Python
- Google Colab
- NumPy
- pandas
- scikit-learn
- Machine Learning
- Statistical Analysis
- Data Visualization
- ESP32

## Research Contributions

- Evaluated machine learning reliability across four different electrical datasets.
- Applied physical-unit holdout validation to investigate generalization.
- Examined warning behavior, probability quality, and distribution shift.
- Conducted controlled comparisons across multiple machine learning models.
- Developed and evaluated a reliability-aware prediction framework.
- Investigated embedded machine learning inference feasibility.

## Limitations and Future Research

- Limited numbers of independent physical units and evaluable electrical events.
- Additional external and prospective validation is necessary.
- Combined reliability indicators did not consistently outperform simpler uncertainty measures.
- Embedded inference validation was limited to prerecorded feature vectors.
- Further investigation is needed before applying the framework to real-world electrical monitoring systems.

Future work will explore improved uncertainty estimation, generalization across changing operating conditions, and practical embedded monitoring.

## Dataset Sources

1. [NASA Lithium-Ion Battery Aging Datasets](https://data.nasa.gov/dataset/li-ion-battery-aging-datasets)

2. [Time Series of Leakage Current of Contaminated Insulators](https://github.com/SFStefenon/LeakageCurrent)

3. [Microchip / IEEE Arc Fault Detection Dataset](https://github.com/MicrochipTech/ml-arc-fault-detection)

4. [Partial Discharge Measurements of Voids in Layered Polymers and Cable Sample](https://doi.org/10.15129/156771c7-0566-43db-8d97-a11180e5d0d6)

The original datasets remain subject to their respective ownership, licensing, and usage terms.

## Acknowledgments

This research was conducted with guidance from my research mentor, Rinkal Jain.

OpenAI ChatGPT assisted with debugging and editing. I independently verified the analyses, results, and final research content.

## Author

Karthik Arumugam

Independent high school research project initiated in August 2026.

Research interests: Electrical Engineering, Machine Learning, Robotics, and Intelligent System Reliability.

## Publication Status

The associated research paper was presented at IEEE IIPEM 2026.

The official publication citation, DOI, and IEEE Xplore link will be added when available.

## Disclaimer

This repository represents experimental academic research.

The methods and models have not been validated for use as real-world electrical safety or protection systems. They are intended for research and educational purposes.


The combined reliability framework did not consistently outperform
simpler uncertainty baselines. The repository preserves this negative
result as part of the study's reliability evaluation.# electrical-fault-warning-reliability
Code and results for evaluating AI reliability in electrical fault warning under changing conditions
