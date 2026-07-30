# Handwritten Digit Recognition using Artificial Neural Networks (ANN)

## Student Information

**Name:** Palak Narang  
**Registration Number:** 23BCE11819  
**Application Number:** IN26011657  
**Batch Number:** 1A  
**Program:** AI/ML Internship Program  
**Department:** Computer Science and Engineering  
**University:** VIT Bhopal University

---

## Objective

The objective of this project is to develop an Artificial Neural Network (ANN) capable of recognizing handwritten digits (0–9) using the MNIST dataset. The project demonstrates data preprocessing, neural network design, model training, prediction, and performance evaluation using TensorFlow/Keras.

---

## Dataset

**Dataset:** MNIST Handwritten Digits Dataset

**Source:** Kaggle

https://www.kaggle.com/datasets/oddrationale/mnist-in-csv

---

## Libraries Used

- Pandas
- NumPy
- Matplotlib
- Seaborn
- TensorFlow / Keras
- Scikit-learn

---

## Methodology

### 1. Data Loading
- Loaded the MNIST training and testing datasets.
- Displayed sample records and dataset information.

### 2. Data Preprocessing
- Checked for missing values.
- Separated features and target labels.
- Normalized pixel values to the range 0–1.
- Converted labels into one-hot encoded vectors.

### 3. Model Architecture
- Input Layer (784 neurons)
- Hidden Layer 1 (128 neurons, ReLU)
- Hidden Layer 2 (64 neurons, ReLU)
- Output Layer (10 neurons, Softmax)

### 4. Model Training
- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Epochs: 10

### 5. Model Evaluation
Generated:
- Test Accuracy
- Confusion Matrix
- Classification Report
- Accuracy vs Epoch Graph
- Loss vs Epoch Graph

---

## Results

- **Algorithm:** Artificial Neural Network (ANN)
- **Framework:** TensorFlow/Keras
- **Epochs:** 10
- Achieved high classification accuracy on the MNIST dataset.
- Successfully classified handwritten digits from 0 to 9.

---

## Conclusion

This project demonstrated the effectiveness of Artificial Neural Networks for handwritten digit recognition. The hidden layers automatically learned meaningful image features, enabling accurate classification. Compared to traditional machine learning methods, deep learning provides superior performance on image-based tasks without requiring manual feature extraction. However, ANN models require greater computational resources and longer training times.

---

## Repository Structure

```text
MPONLINE-Assignment-8/
│
├── Assignment-8.ipynb
├── README.md
└── .gitignore
```

---

## Author

**Palak Narang**

B.Tech Computer Science and Engineering  
VIT Bhopal University
