# Fashion-MNIST Deep Learning Benchmark

A systematic comparison of **Deep Learning architectures** (Softmax Regression, Multi-Layer Perceptrons, and Convolutional Neural Networks) and **hyperparameter tuning** on the **Fashion-MNIST** dataset (70,000 grayscale images across 10 apparel classes), built with **Python** and **TensorFlow / Keras**.

<div align="center">
  <img src="assets/dataset_samples.png" alt="Fashion-MNIST Dataset Samples" width="95%"/>
</div>

---

## Results Summary

| Model | Architecture | Test Accuracy | Parameters |
| :--- | :--- | :---: | :---: |
| **Softmax Regression** | Linear baseline (`Dense(10)`) | 84.68% | 7,850 |
| **MLP A** | 1 hidden layer (`128` units) | 87.84% | 101,770 |
| **MLP B** | 2 hidden layers (`256 → 128` units) | 87.74% | 235,146 |
| **CNN** | `Conv2D` + `MaxPooling2D` + `Dense` | **89.20%** | **225,034** |

> **Key Takeaway:** The **CNN** outperforms both MLPs (**89.20%** vs **87.84%**) while using **fewer parameters than MLP B** (`225k` vs `235k`), demonstrating the importance of preserving 2D spatial inductive bias in image classification.

---

## Visual Analysis

### CNN Learning Curves
<div align="center">
  <img src="assets/cnn_learning_curves.png" alt="CNN Learning Curves" width="85%"/>
</div>

### Hyperparameter Sensitivity
Systematic ablation across **learning rate** (`0.1` → `0.0001`), **batch size** (`32` → `512`), and **dropout regularization** (`0.0` → `0.5`):

<div align="center">
  <img src="assets/hyperparam_learning_rate.png" alt="Learning Rate Impact" width="85%"/>
  <img src="assets/hyperparam_dropout.png" alt="Dropout Impact" width="85%"/>
</div>

### Baseline Error Analysis (Confusion Matrix)
<div align="center">
  <img src="assets/softmax_confusion_matrix.png" alt="Softmax Confusion Matrix" width="70%"/>
</div>

---

## Repository Structure

```text
fashion-mnist-cnn-benchmark/
├── fashion_mnist_benchmark.ipynb   # Full experiment notebook (French commentary & outputs)
├── assets/                         # Extracted figures (samples, learning curves, ablations, confusion matrix)
├── requirements.txt                # Python dependencies
└── README.md
```

---

## Getting Started

```bash
git clone https://github.com/bilalkhajob-ai/fashion-mnist-cnn-benchmark.git
cd fashion-mnist-cnn-benchmark
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook fashion_mnist_benchmark.ipynb
```

---

## Author

**Bilal Khafifi Azzaoui** — M1 Computer Science (Vision & Intelligent Machines — VMI) @ Université Paris Cité  
[LinkedIn](https://www.linkedin.com/in/bilal-khafifi-azzaoui-80a462335/) · [Portfolio](https://bilalkhajob-ai.github.io/Website-Resume/)
