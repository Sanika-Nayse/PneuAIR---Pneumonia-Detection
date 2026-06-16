# 🩺 PneuAIR: Pneumonia Detection Using Deep Learning

## Overview

PneuAIR is a Deep Learning-based pneumonia detection system developed using chest X-ray images. The objective of this project is to automatically identify pneumonia cases from radiographic images and assist in early diagnosis.

The project compares multiple deep learning architectures and evaluates their performance using standard medical image classification metrics.

---

## Problem Statement

Pneumonia is a respiratory infection that affects millions of people worldwide. Manual diagnosis using chest X-rays requires experienced radiologists and can be time-consuming.

This project explores how Deep Learning can be used to analyze chest X-ray images and classify them as:

* Normal
* Pneumonia

---

## Dataset

The dataset consists of labeled Chest X-Ray (CXR) images.

Classes:

* Normal
* Pneumonia

Dataset split:

* Training Set (90%)
* Testing Set (10%)

---

## Methodology

### 1. Data Collection

Chest X-ray images were collected from publicly available medical imaging datasets.

---

### 2. Data Preprocessing

Before training the models, all images underwent preprocessing:

* Image resizing (224 × 224)
* Pixel normalization
* Image augmentation

  * Rotation
  * Horizontal flipping
  * Zooming
  * Rescaling

Purpose:

* Improve model generalization
* Reduce overfitting
* Increase dataset diversity

---

### 3. Dataset Splitting

The dataset was divided into:

* 90% Training Data
* 10% Testing Data

This ensures unbiased model evaluation.

---

### 4. Model Development

Multiple deep learning architectures were experimented with:

#### CNN

A custom Convolutional Neural Network built from scratch.

#### VGG16

Transfer learning model known for strong image classification performance.

#### ResNet50

Residual Network capable of learning deeper image representations.

#### InceptionV3

Efficient architecture using parallel convolutional operations.

#### InceptionResNetV2

Combination of Inception modules and residual connections.

#### EfficientNetV2L

Optimized architecture with better accuracy-to-parameter efficiency.

---

### 5. Transfer Learning

Pre-trained ImageNet weights were used to leverage previously learned visual features.

Benefits:

* Faster convergence
* Improved accuracy
* Reduced training time

---

### 6. Fine-Tuning

Selected layers were unfrozen and retrained using:

* Adam Optimizer
* Adaptive Learning
* ReLU Activation
* Sigmoid Activation

Purpose:

* Adapt generic image features to medical imaging tasks.

---

### 7. Ensemble Learning

To improve robustness, predictions from top-performing models were combined.

Models included:

* InceptionResNetV2
* VGG16

Ensemble learning helped improve classification performance and reduce prediction variance.

---

### 8. Model Evaluation

Performance was evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC Score
* Loss

A Confusion Matrix was also used to analyze prediction results.

---

## Results

The trained model successfully classified chest X-ray images into:

* Normal
* Pneumonia

The ensemble approach produced better performance than individual models by combining the strengths of multiple architectures.

---

## Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* Pandas
* OpenCV
* Matplotlib
* Seaborn
* Scikit-learn

---

## Key Learnings

Through this project I learned:

* Medical image preprocessing
* Data augmentation techniques
* CNN architecture design
* Transfer Learning
* Fine-Tuning pre-trained models
* Ensemble Learning
* Deep Learning model evaluation
* Healthcare AI applications

---

## Future Improvements

* Explainable AI using Grad-CAM
* Deployment using Flask or Streamlit
* Multi-class lung disease classification
* Real-time hospital integration
* Larger clinical datasets for improved generalization

