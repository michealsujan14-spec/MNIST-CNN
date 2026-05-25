# MNIST-CNN
CNN-based handwritten digit classification using PyTorch and MNIST dataset with 99.24% test accuracy.
# MNIST CNN Classification using PyTorch

## Project Overview
This project implements a Convolutional Neural Network (CNN) using PyTorch to classify handwritten digits from the MNIST dataset.

The model is trained using Conv2D layers, activation functions, and optimization techniques to achieve high classification accuracy.

---

## Dataset
Dataset used:
- MNIST Handwritten Digit Dataset
- 60,000 training images
- 10,000 testing images
- Image size: 28×28 grayscale

---

## Model Architecture

CNN Architecture:

Input (1×28×28)
→ Conv2D
→ ReLU
→ MaxPool
→ Conv2D
→ ReLU
→ MaxPool
→ Flatten
→ Fully Connected Layers
→ Output (10 Classes)

---

## Technologies Used

- Python
- PyTorch
- Torchvision
- Matplotlib
- NumPy

---

## Training Results

| Metric | Value |
|---|---:|
| Training Accuracy | 99.9% |
| Test Accuracy | 99.24% |

---

## Features

- Custom CNN architecture
- GPU/CPU device support
- Training and testing pipeline
- Loss and accuracy visualization
- Model saving and loading

---

## Installation

```bash
pip install -r requirements.txt
```

Run training:

```bash
python train.py
```

Run testing:

```bash
python test.py
```

---

## Future Improvements

- Data augmentation
- Hyperparameter tuning
- Batch normalization
- Dropout regularization
- Experiment tracking

---

## Author

GitHub: Micheal Sujan
