# Handwritten Digit Classification using Deep Learning (Keras)

## Overview

This project implements a Handwritten Digit Classification system using a Deep Neural Network built with TensorFlow/Keras. The model is trained on the MNIST dataset, a widely used benchmark dataset containing grayscale images of handwritten digits (0–9).

The objective is to accurately recognize and classify handwritten digits using deep learning techniques.

---

## Dataset

- Dataset: MNIST (built-in Keras dataset)
- Training Images: 60,000
- Testing Images: 10,000
- Image Size: 28 × 28 pixels
- Classes: 10 (Digits 0–9)

The dataset is automatically loaded using:

```python
from tensorflow.keras.datasets import mnist
```

---

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn

---

## Model Architecture

The neural network consists of:

1. Input Layer (784 features after flattening)
2. Dense Hidden Layer with ReLU Activation
3. Dense Hidden Layer with ReLU Activation
4. Output Layer with Softmax Activation

Example:

```python
model = Sequential([
    Flatten(input_shape=(28, 28)),
    Dense(128, activation='relu'),
    Dense(64, activation='relu'),
    Dense(10, activation='softmax')
])
```

---

## Data Preprocessing

- Normalize pixel values from 0–255 to 0–1
- Flatten images before feeding into the neural network
- One-hot encoding for labels (if required)

---

## Training

```python
model.compile(
    optimizer='adam',
    loss='sparse_categorical_crossentropy',
    metrics=['accuracy']
)

model.fit(X_train, y_train, epochs=10)
```

---

## Results

- Achieved high classification accuracy on the MNIST test set.
- Successfully predicts handwritten digits from unseen images.
- Demonstrates the effectiveness of deep neural networks for image classification tasks.

---

## Project Structure

```
Handwritten-Digit-Classification/
│
├── digit_classification.ipynb
├── README.md
└── requirements.txt
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Handwritten-Digit-Classification.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook or Python script.

---

## Future Improvements

- Convolutional Neural Networks (CNNs)
- Hyperparameter Tuning
- Data Augmentation
- Model Deployment using Flask/Streamlit
- Real-time Digit Recognition

---

## Sample Prediction

The trained model takes a 28×28 grayscale image as input and predicts the corresponding digit (0–9) with high accuracy.

---

## Author

Satyaswaroop Das
