# ML-Based Alert Triage for a Wazuh SOC

**Creation of a machine learning-based alert triage module to reduce false positives in a Wazuh-based SOC**

Course project for **Deep Learning in Cybersecurity (DLC)**, Astana IT University, 3rd year, trimester 2026–2027.

Talpyn Makhatbek, Ayaulym Abilgazy, Sayat Abdirayim, Tursynbek Aitzhan 
(DLC52-EN-P58)

## Goal

Wazuh raises far more alerts than a SOC analyst can check, and most of them are false positives. This project builds a module that scores each alert and ranks it, so analysts see likely real incidents first and noise is pushed down.

## Approach

1. Collect and audit alert / flow data, with leakage-free train, validation and test splits.
2. Train classical baselines (logistic regression, tree-based) and deep models (MLP and later architectures from the course).
3. Evaluate with PR-AUC, F1, precision, recall and false positive rate, not accuracy.
4. Plug the best model into a triage step that labels Wazuh alerts by priority.

## Repository structure

```
assignments/   course assignments (Assignment 1: leakage-free data prep + MLP IDS on CIC-IDS2017)
src/           project code (data, models, triage module)
notebooks/     experiments and analysis
reports/       reports and figures
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install torch scikit-learn pandas numpy matplotlib jupyter
```

Datasets are not stored in this repository. See each assignment folder for download steps.

## Status

Work in progress.
