# 🧪 Turmeric Plant Leaf Disease Classification

A **deep learning–based image classification system** that identifies healthy and diseased turmeric leaves using multiple neural network models trained on plant image datasets. Transfer learning with pre-trained models like InceptionV3, ResNet, EfficientNet and classical ML methods such as Random Forest were explored, evaluated, and compared.

---

## 🧠 🔍 Project Overview

Plants such as turmeric are susceptible to various diseases that affect productivity and crop quality. Early and accurate detection of leaf diseases helps farmers take timely action and reduce losses. This project applies **computer vision and deep learning** techniques to automatically classify turmeric leaf images into healthy or diseased categories. :contentReference[oaicite:1]{index=1}

---

## 📊 Features

✔ Uses pre-trained CNN models for robust visual feature extraction  
✔ Implements multiple architectures and compares performance  
✔ Demonstrates classical ML baseline for comparison  
✔ Provides Jupyter notebooks for model training and evaluation  
✔ Designed for research and agricultural AI applications

---

## 📂 Repository Contents

- `CombinedModelsFinal.ipynb` – Combined model training and evaluation notebook  
- `MMSInceptionV3Final.ipynb` – Transfer learning with **InceptionV3**  
- `MMSResNetFinal.ipynb` – Transfer learning with **ResNet**  
- `MMSEfficientNetFinal.ipynb` – Transfer learning with **EfficientNet**  
- `MMSRandomForestFinal.ipynb` – Baseline using **Random Forest**  
- Other helper notebooks for experimentation

*(All code is written in Jupyter Notebooks using Python)*

---

## 📈 Results & Evaluation

Each notebook includes:

- Dataset loading and pre-processing
- Model training and validation
- Performance metrics (accuracy, loss curves)
- Confusion matrix visualization
- Comparison table showing model performance

> Using transfer learning models improves feature learning for plant disease detection even with limited labeled images. :contentReference[oaicite:2]{index=2}

---

## 🛠️ Dependencies

To run the notebooks, install the following:

```bash
pip install tensorflow keras numpy pandas matplotlib scikit-learn opencv-python
