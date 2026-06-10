# Handwritten Digit Classification using TensorFlow & Keras

## Overview

This project implements a Handwritten Digit Classification model using an Artificial Neural Network (ANN) built with TensorFlow/Keras. The model is trained on the MNIST dataset to recognize handwritten digits from 0 to 9.

The project demonstrates the complete deep learning workflow, including data preprocessing, model building, training, evaluation, and performance visualization.

---

## Dataset

**MNIST Handwritten Digits Dataset**

- 60,000 Training Images
- 10,000 Testing Images
- Image Size: 28 × 28 Pixels
- 10 Output Classes (Digits 0–9)

Dataset loaded directly from Keras:

```python
from tensorflow import keras
(X_train, y_train), (X_test, y_test) = keras.datasets.mnist.load_data()
```

---

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-Learn

---

## Data Preprocessing

- Normalized pixel values from 0–255 to 0–1
- Flattened 28×28 images into feature vectors
- Split training data with 20% validation data

---

## Model Architecture

```text
Input Layer (28×28)

↓ Flatten

Dense Layer (128 neurons, ReLU)

↓
Dense Layer (32 neurons, ReLU)

↓
Output Layer (10 neurons, Softmax)
```

---

## Training Configuration

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Epochs: 25
- Validation Split: 20%

```python
model.compile(
    loss='sparse_categorical_crossentropy',
    optimizer='Adam',
    metrics=['accuracy']
)
```

---

## Evaluation

The trained model predicts handwritten digits on unseen test data and evaluates performance using:

```python
from sklearn.metrics import accuracy_score
accuracy_score(y_test, y_pred)
```

---

## Visualizations

The project includes:

- Training Loss vs Validation Loss
- Training Accuracy vs Validation Accuracy
- Sample Digit Predictions
- Dataset Image Visualization

---

## Project Structure

```text
Handwritten-Digit-Classification/
│
├── mnistdataset.ipynb
├── README.md
└── requirements.txt
```

---

## Key Learning Outcomes

- Neural Network Architecture Design
- Image Data Preprocessing
- Model Training and Validation
- Multi-Class Classification
- Performance Evaluation
- Deep Learning using TensorFlow/Keras

---

## Future Improvements

- Convolutional Neural Networks (CNNs)
- Hyperparameter Tuning
- Model Deployment with Streamlit
- Real-Time Digit Recognition

---

## Author

Satyaswaroop Das
