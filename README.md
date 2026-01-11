## Overview

This repository contains the implementation of a **Quantum-Inspired Convolutional Neural Network (QCNN)** for intrusion detection in Internet of Medical Things (IoMT) networks, enhanced with **SHAP (SHapley Additive exPlanations)** for model interpretability.

## 📂 Files Included
- `Explainable_QCNN_IDS_with_SHAP.ipynb`: The main notebook.
- `README.md`: Project documentation.


## Dataset

**CIC-IoMT 2024 WiFi MQTT Dataset**
- **Source**: Canadian Institute for Cybersecurity
- **Features**: 46 network traffic features
- **Attack Types**: 18 IoMT-specific attacks (DDoS, DoS, MITM, Recon, etc.)
- **Samples**: 100,000 (stratified sampling)
- **Classes**: Binary (Benign vs Attack)

Download: [CIC-IoMT 2024](https://www.unb.ca/cic/datasets/iomt-dataset-2024.html)


## ⚡ How to Run the Notebook
1. Clone the repository:
   ```sh
   git clone https://github.com/MarwenPhd/Explainable_QCNN_IDS_with_SHAP
