# Slow-Rate DoS Attack Detection Using a Hybrid Quantum-Classical CNN

## Overview

This project investigates the use of a Hybrid Quantum-Classical Convolutional Neural Network (HQCNN) for detecting Slow-Rate Denial-of-Service (DoS) attacks in network traffic.

The research explores whether incorporating a variational quantum circuit into a classical CNN architecture can improve the detection of Slow-Rate DoS attacks compared to a classical approach.

The implementation uses the CIC-IDS2017 dataset and focuses on detecting Slowloris and Slowhttptest attacks.

## Research Objectives

- Develop a classical 1D CNN baseline for Slow-Rate DoS attack detection.
- Investigate a hybrid quantum-classical architecture using an eight-qubit variational circuit.
- Evaluate both approaches across different experimental setups.
- Examine the models' ability to detect attacks originating from previously unseen attack tools.

## Methodology

### 1. Dataset and Preprocessing

The project uses the CIC-IDS2017 dataset, focusing on BENIGN, DoS Slowloris, and DoS Slowhttptest traffic.

The preprocessing pipeline includes:
- Feature selection using 16 selected network-flow features.
- Ordering features by their characteristics, including timing, packet size, rates, and TCP/header information.
- Signed logarithmic transformation.
- Standardisation using statistics calculated from training data.

### 2. Classical CNN Baseline

A lightweight 1D CNN is implemented using PyTorch.

The architecture consists of:
- Two convolutional layers with ReLU activation.
- Max pooling.
- An eight-dimensional bottleneck representation.
- Dropout and a dense output layer for binary classification.

The model is trained using class-weighted binary cross-entropy, the Adam optimiser, and early stopping.

Experiments are conducted using five random seeds across three experimental setups.

### 3. Hybrid Quantum-Classical Model

The second stage investigates a quantum model operating on the eight-dimensional representations extracted by the trained classical CNN.

The architecture consists of:
- An eight-qubit quantum circuit.
- Angle embedding using RY rotations.
- Three variational layers with trainable rotations and entangling CNOT gates.
- Pauli-Z expectation-value measurements.
- A dropout and dense output layer for attack classification.

The quantum circuit is simulated using a PyTorch state-vector implementation and validated against PennyLane.

The quantum model is trained on the frozen CNN representations, replacing the classical classification head.

## Experimental Setups

Three configurations are considered:

| Setup | Training | Testing |
|---|---|---|
| A – Mixed | Both attack tools | Both attack tools |
| B | Slowloris | Slowhttptest |
| C | Slowhttptest | Slowloris |

The latter two configurations evaluate the models' ability to generalise to an unseen attack tool.

## Technologies Used

- Python
- PyTorch
- PennyLane
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Google Colab

## Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- False Positive Rate
- Missed Attack Rate
- Area Under the ROC Curve (AUC)

The classical CNN experiments use five random seeds. The current quantum model experiments use one seed per setup and are intended as preliminary experimental results.

## Current Research Scope

The project investigates whether a hybrid quantum-classical architecture can improve Slow-Rate DoS attack detection compared with a classical CNN baseline.

The current implementation uses ideal, noise-free quantum circuit simulation on a classical computer. Further experiments, including additional random seeds and comparisons, are needed to draw conclusions about the effectiveness of the quantum approach.

## Repository Structure

```text
slow-rate-dos-detection/
│
├── README.md
│
├── notebooks/
│   ├── 01_classical_cnn_baseline.ipynb
│   └── 02_quantum_model.ipynb
│
└── requirements.txt
```

## Execution

The notebooks are designed to run in Google Colab.

1. Open the classical CNN notebook.
2. Provide the required preprocessed dataset files.
3. Run the notebook to train the baseline and generate the CNN bottleneck representations.
4. Provide the generated CNN representations to the quantum model notebook.
5. Run the quantum model notebook to train and evaluate the hybrid quantum component.

The dataset and generated intermediate files are not included in this repository.

## Research Status

This is an ongoing undergraduate research project. The implementation and experiments are being developed to investigate the applicability of quantum machine learning to network intrusion detection.

