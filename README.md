# Cats vs Dogs Image Classification using CNN and Hyperparameter Tuning

## Project Overview

This project implements a Convolutional Neural Network (CNN) to classify images as Cats or Dogs. The model is optimized using Keras Tuner to automatically search for the best hyperparameters, improving classification performance.

---

## Features

- Binary Image Classification
- Deep CNN Architecture
- Two Hidden Dense Layers
- Batch Normalization
- Data Augmentation
- Hyperparameter Tuning using Keras Tuner
- Accuracy and Loss Visualization
- Classification Report
- Confusion Matrix
- Model Saving

---

## Dataset

Dataset: Microsoft Cats and Dogs Dataset

https://www.kaggle.com/datasets/tongpython/cat-and-dog

---

## Technologies Used

- Python
- TensorFlow
- Keras
- Keras Tuner
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

---

## CNN Architecture

Input (224×224×3)

↓

Data Augmentation

↓

Rescaling

↓

Conv2D + BatchNormalization + MaxPooling

↓

Conv2D + BatchNormalization + MaxPooling

↓

Conv2D + BatchNormalization + MaxPooling

↓

Conv2D + BatchNormalization + MaxPooling

↓

Global Average Pooling

↓

Dense Layer (Hyperparameter Tuned)

↓

Dropout

↓

Dense Layer (Hyperparameter Tuned)

↓

Dropout

↓

Softmax Output Layer

---

## Hyperparameters Tuned

- Number of filters
- Dense layer neurons
- Dropout rate
- Learning rate

---

## Evaluation Metrics

- Test Accuracy
- Test Loss
- Classification Report
- Confusion Matrix

---

## Results

- Test Accuracy: 0.7261492609977722
- Test Loss: 0.53822922706604


---

## Future Improvements

- Transfer Learning using EfficientNet
- Mobile Deployment using TensorFlow Lite
- Real-time Webcam Classification
- Multi-class Animal Classification

---

## Author

Anushitha R
