# Facial Expression Recognition using VGG16

## 📘 Overview
This repository contains the implementation of **Assignment 1** for the **Deep Learning (CS452)** course at **NUCES FAST Islamabad**.  
The goal of this assignment is to recognize **facial expressions** and predict **valence** and **arousal** values using **Convolutional Neural Networks (CNNs)**.

The task explores **affective computing**, where human emotions are quantified using facial cues. The model is trained to classify facial expressions into eight emotion categories and also predict continuous values for **valence** (positivity/negativity) and **arousal** (excitement/calmness).

---

## 🧠 Dataset
The dataset contains cropped facial images (224×224 RGB) and accompanying annotations:
- **Expression labels (0–7)**  
  - 0: Neutral  
  - 1: Happy  
  - 2: Sad  
  - 3: Surprise  
  - 4: Fear  
  - 5: Disgust  
  - 6: Anger  
  - 7: Contempt  
- **Valence** ∈ [-1, +1]
- **Arousal** ∈ [-1, +1]
- **68 facial landmarks** and **bounding box coordinates** (stored in `.npy` files)

You can access the dataset using your FAST email ID via:  
📂 [Dataset Link](https://drive.google.com/file/d/1PdQBPUuHSBfEtK30cV2IIpRFBJ4-8B78/view?usp=sharing)

---

## 🧩 Model Architecture
This implementation uses **VGG16** as the baseline CNN architecture for emotion classification and continuous regression tasks.  
The notebook includes:
- Feature extraction using pretrained **VGG16**
- Added fully connected layers with **Dropout** regularization
- Two heads:
  - **Classification head** → emotion recognition (softmax)
  - **Regression head** → valence & arousal prediction (linear)

Other architectures such as **ResNet** or **MobileNet** may also be compared as per the assignment requirements.

---

## ⚙️ Training Details
- **Input size:** 224×224 RGB images  
- **Batch size:** 32  
- **Optimizer:** Adam  
- **Loss functions:**
  - Categorical Crossentropy (for classification)
  - Mean Squared Error (for valence/arousal regression)
- **Metrics:** Accuracy, F1-Score, Cohen’s Kappa, ROC-AUC, RMSE, CORR, SAGR, CCC  
- **Framework:** TensorFlow / Keras

---

## 📈 Evaluation Metrics
### *Categorical (Emotion Classification)*
| Metric | Description |
|--------|-------------|
| Accuracy | Overall classification accuracy |
| F1-Score | Harmonic mean of precision and recall |
| Cohen’s Kappa | Statistical measure of inter-annotator agreement |
| ROC-AUC | Area under ROC curve |
| AUC-PR | Area under Precision-Recall curve |

### *Continuous (Valence & Arousal Prediction)*
| Metric | Description |
|--------|-------------|
| RMSE | Root Mean Square Error |
| CORR | Pearson Correlation |
| SAGR | Sign Agreement Metric |
| CCC | Concordance Correlation Coefficient |

---

## 🧰 Requirements
Install the following dependencies before running the notebook:
```bash
pip install tensorflow numpy matplotlib scikit-learn scipy
```

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/DL-Assignment1.git
   cd DL-Assignment1
   ```
2. Open the notebook:
   ```bash
   jupyter notebook I222018_Code.ipynb
   ```
3. Run all cells to train and evaluate the VGG16 model.

---

## 📊 Results
The notebook demonstrates:
- Model training and validation curves (loss and accuracy vs epochs)  
- Evaluation metrics comparison  
- Visualization of correctly and incorrectly classified images  
- Regression plots for valence and arousal prediction

---

## 🧑‍💻 Author
**Name:** Ahmad Luqman  
**FAST ID:** I222018  
**Course:** Deep Learning (CS452)  
**Instructor:** Ma'am Mahnoor Tariq

---

## 📝 License
This project is submitted as part of the coursework for **CS452 - Deep Learning** at **NUCES FAST Islamabad**.  
All rights reserved © 2025.
