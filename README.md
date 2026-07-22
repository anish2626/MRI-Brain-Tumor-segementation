# 🧠 MRI Brain Tumor Segmentation using U-Net

[![Python](https://img.shields.io/badge/Python-3.10-blue.svg)]()
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)]()
[![Keras](https://img.shields.io/badge/Keras-Deep%20Learning-red.svg)]()
[![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green.svg)]()
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)]()

## 📌 Overview

This project implements a **2D U-Net Deep Learning architecture** for **MRI Brain Tumor Segmentation** using the **BRATS 2020 dataset**.

The model automatically identifies and segments different tumor regions from multimodal MRI scans, assisting in accurate diagnosis and treatment planning. The project demonstrates the complete deep learning pipeline including preprocessing, model training, evaluation, and visualization of segmentation results.

---

## 🎯 Problem Statement

Brain tumor segmentation is a crucial task in medical imaging that helps radiologists identify tumor boundaries accurately for diagnosis and treatment planning.

Manual segmentation is time-consuming and prone to variability. This project automates the segmentation process using a **2D U-Net Convolutional Neural Network**, providing an efficient and reliable solution for biomedical image analysis.

---

# 🚀 Features

- MRI Brain Tumor Segmentation
- U-Net Deep Learning Architecture
- BRATS 2020 Dataset
- TensorFlow/Keras Implementation
- Multi-class Tumor Segmentation
- Image Preprocessing Pipeline
- Custom Data Generator
- Dice Coefficient Evaluation
- Mean IoU Evaluation
- Visualization of Predictions
- Performance Comparison

---

# 🩺 Dataset

**Dataset:** BRATS 2020

MRI Modalities Used

- T1
- T1CE
- T2
- FLAIR

Tumor Classes

- Necrotic Tumor
- Edema
- Enhancing Tumor

Dataset Link

https://www.kaggle.com/datasets/awsaf49/brats20-dataset-training-validation

---

# 🏗️ Project Architecture

```
MRI Dataset
      │
      ▼
Data Preprocessing
      │
      ▼
Normalization
      │
      ▼
Slice Extraction
      │
      ▼
Custom Data Generator
      │
      ▼
2D U-Net Model
      │
      ▼
Training
      │
      ▼
Prediction
      │
      ▼
Evaluation
      │
      ▼
Visualization
```

---

# 🧠 U-Net Architecture

The model consists of:

### Encoder

- Convolution Layers
- ReLU Activation
- MaxPooling

### Bottleneck

- High-level feature extraction

### Decoder

- UpSampling
- Skip Connections
- Feature Concatenation

### Output Layer

- Pixel-wise Segmentation
- Softmax Activation

---

# 📊 Model Performance

| Metric | Score |
|---------|---------|
| Accuracy | **0.9896** |
| Loss | **0.0288** |
| Mean IoU | **0.50** |
| Dice Coefficient | **0.4723** |
| Precision | **0.9933** |
| Sensitivity | **0.9859** |
| Specificity | **0.9976** |

---

# 📈 Class-wise Dice Score

| Tumor Region | Dice Score |
|--------------|------------|
| Necrotic | 0.3219 |
| Edema | 0.6435 |
| Enhancing Tumor | 0.4571 |

---

# 🖼️ Sample Results

## Ground Truth

(Add Image)

## Predicted Segmentation

(Add Image)

---

# 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- OpenCV
- Matplotlib
- Scikit-Learn
- Nibabel

---

# 📂 Repository Structure

```
MRI-Brain-Tumor-Segmentation/
│
├── MRI_SEGMENTATION.ipynb
├── README.md
├── requirements.txt
├── LICENSE
├── images/
│     ├── architecture.png
│     ├── prediction.png
│     ├── results.png
│
└── report/
      └── MRI_Brain_Tumor_Segmentation_Report.pdf
```

---

# ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/MRI-Brain-Tumor-Segmentation.git
```

Move into the project folder

```bash
cd MRI-Brain-Tumor-Segmentation
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the notebook

```bash
jupyter notebook MRI_SEGMENTATION.ipynb
```

---

# 📋 Requirements

```
tensorflow
keras
numpy
opencv-python
matplotlib
scikit-learn
nibabel
pandas
```

---

# 🎯 Applications

- Medical Image Segmentation
- Computer Vision
- Biomedical Imaging
- Healthcare AI
- Deep Learning
- Clinical Decision Support

---

# 🔮 Future Improvements

- Attention U-Net
- U-Net++
- 3D U-Net
- Vision Transformers
- MONAI Framework
- Improved Dice Loss
- Clinical Deployment

---

# 👨‍💻 Authors

**Anish Kumar Maganti**

B.Tech Artificial Intelligence  
Mahindra University

GitHub: https://github.com/anish2626

LinkedIn: https://www.linkedin.com/in/anish-kumar-maganti-b6247338a

---

# ⭐ If you found this project useful, consider giving it a star!
