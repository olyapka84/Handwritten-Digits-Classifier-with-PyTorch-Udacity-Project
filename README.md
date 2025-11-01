# Handwritten Digit Recognition — PyTorch MNIST Project

A simple neural network for recognizing handwritten digits using the MNIST dataset and PyTorch.

## 🎯 Project Goal
Build, train, and evaluate a neural network capable of classifying handwritten digits (0–9).  
This serves as a proof of concept for an OCR (Optical Character Recognition) system that can later be applied to real handwritten text.

---

## 🧩 Steps Overview

### 1. Data Loading & Preprocessing
- Load MNIST data from `torchvision.datasets`
- Convert to tensors and normalize using PyTorch transforms
- Flatten images and create `DataLoader` objects for training and testing

### 2. Data Visualization
- Display sample digits from the dataset
- Examine the input shape before and after transformations
- Justify preprocessing choices (normalization, flattening)

### 3. Model Building
- Define a simple feedforward neural network in PyTorch
- Include hidden layers with activation functions
- Use an appropriate loss function (CrossEntropyLoss)
- Choose an optimizer (SGD / Adam)

### 4. Training & Evaluation
- Train the model on the training dataset
- Evaluate accuracy on the test dataset
- Tune hyperparameters (learning rate, epochs, hidden units)
- Target accuracy: **≥ 90%** on the test set

### 5. Saving the Model
- Save the final trained model with `torch.save()` for future inference or deployment

---

## 🛠️ Tech Stack
- Python
- PyTorch
- torchvision
- matplotlib / numpy / tqdm

---

## 🚀 How to Run
1. Create and activate a virtual environment
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the notebook in `notebooks/`:
   ```bash
   jupyter notebook mnist_ocr.ipynb
   ```
4. Train the model and verify test accuracy ≥ 90%
5. Save your model using:
   ```python
   torch.save(model.state_dict(), "models/mnist_model.pth")
   ```

---

## 📊 Results
Achieved **over 90% test accuracy** after tuning model parameters.  
Demonstrated basic OCR capability using deep learning on image data.

---

## 🧠 Key Learnings
- How to preprocess image data with `torchvision.transforms`
- Building and training neural networks from scratch in PyTorch
- Evaluating and saving trained models for reuse

---

This project was part of a deep learning coursework focused on computer vision fundamentals.
