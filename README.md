# CrowdGuard-Inspired Backdoor Defense in Federated Learning

## Project Overview

This project implements a secure Federated Learning (FL) pipeline designed to detect and mitigate backdoor attacks using hidden layer activation analysis. The implementation is inspired by the NDSS 2024 research paper **“CrowdGuard: Federated Backdoor Detection in Federated Learning”**.

Federated Learning allows multiple clients to collaboratively train a machine learning model without sharing raw data. However, malicious clients can poison the training process by injecting backdoor triggers into local updates. This project simulates such attacks and introduces a defense mechanism to identify and filter suspicious client updates before global aggregation.

The notebook demonstrates a lightweight practical implementation of CrowdGuard-inspired anomaly detection using PyTorch and ResNet18 on the CIFAR-10 dataset.

---

# What We Implemented in the Jupyter Notebook

The notebook contains the complete end-to-end implementation of a secure federated learning workflow, including:

## 1. CIFAR-10 Dataset Preparation

- Loaded and preprocessed the CIFAR-10 dataset
- Distributed the dataset across multiple federated clients
- Simulated local client datasets for decentralized training

---

## 2. Backdoor Attack Simulation

We simulated a targeted backdoor attack where:

- One malicious client poisons its local dataset
- A small 4×4 white square trigger is inserted into images
- Triggered images are relabeled to a target class (`Label 0`)
- 20% of the malicious client’s local data is poisoned

This creates a hidden malicious behavior where the model behaves normally on clean images but misclassifies trigger-containing images.

---

## 3. Modified ResNet18 Architecture

We implemented a customized ResNet18 model optimized for CIFAR-10:

- Replaced the original 7×7 convolution with a 3×3 convolution
- Removed the initial max-pooling layer
- Improved feature preservation for 32×32 images

The model is trained locally on each federated client.

---

## 4. Federated Learning using FedAvg

The notebook simulates multiple communication rounds where:

1. The global model is distributed to clients
2. Each client trains locally
3. Local model updates are returned to the server
4. FedAvg aggregation combines benign client updates

This reproduces the core Federated Learning workflow.

---

## 5. Hidden Layer Activation Analysis

The main defense mechanism is based on analyzing hidden layer feature activations.

Using PyTorch forward hooks, feature maps are extracted from:
- layer1
- layer2
- layer3
- layer4

These activations are compared between:
- the global model
- and each client model

---

## 6. Cosine Similarity Based Detection

The notebook computes cosine similarity between hidden layer activations to identify abnormal client behavior.

An anomaly score is generated using activation distance:

D = 1 - mean(cosine_similarity)

Clients whose activation behavior significantly deviates from the global model are considered suspicious.

---

## 7. Statistical Filtering of Malicious Clients

To identify malicious clients:

- Mean and standard deviation of anomaly scores are computed
- Threshold = mean + standard deviation
- Clients exceeding the threshold are excluded from aggregation

This prevents poisoned updates from corrupting the global model.

---

## 8. Evaluation Metrics

The notebook evaluates:

### Clean Accuracy
Accuracy on normal CIFAR-10 images

### Attack Success Rate (ASR)
How often the trigger successfully fools the model

### Detection Reliability
How consistently the defense identifies the malicious client

Final results showed:
- High clean accuracy (~88%)
- Significant reduction in ASR (~10%)
- Reliable malicious client detection across rounds

---

# Research Paper Inspiration

This project is inspired by the NDSS 2024 paper:

**“CrowdGuard: Federated Backdoor Detection in Federated Learning”**

The original paper proposes:
- Hidden Layer Backdoor Inspection Metric (HLBIM)
- Iterative pruning
- Hidden neuron behavior analysis
- Robust client feedback aggregation
- Secure enclave based validation

Our implementation reproduces a simplified practical subset of these concepts for educational and experimental purposes.

Instead of fully implementing the complete CrowdGuard architecture, this project focuses on:
- activation-based anomaly detection,
- cosine similarity auditing,
- and statistical filtering of suspicious updates.

This makes the implementation lightweight, understandable, and executable on standard local systems without requiring specialized hardware or distributed infrastructure.

---

# Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Federated Learning (FedAvg)
- ResNet18

---

# Conclusion

This project demonstrates how hidden layer activation analysis can be used to defend Federated Learning systems against backdoor attacks while maintaining strong classification performance.

The implementation combines:
- Deep Learning
- Federated Learning
- AI Security
- Anomaly Detection

into a practical experimental pipeline suitable for:
- academic projects,
- research demonstrations,
- and FL security experimentation.
