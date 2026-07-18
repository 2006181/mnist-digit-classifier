# 🧠 MNIST Handwritten Digit Classifier using PyTorch

A Deep Learning project that classifies handwritten digits (0–9) using **PyTorch** and the **MNIST dataset**. This project demonstrates the complete workflow of building, training, evaluating, and saving a neural network model.

## 🚀 Features

* Built using PyTorch
* Neural Network with `nn.Module`
* Data loading using `DataLoader`
* ReLU activation function
* CrossEntropyLoss
* Adam Optimizer
* Model evaluation on test dataset
* Save and load trained model

## 🛠️ Technologies Used

* Python
* PyTorch
* Torchvision
* Matplotlib
* Jupyter Notebook

## 📂 Repository Files

```text
MNIST_project.ipynb      # Training and testing notebook
mnist_digit_model.pth    # Trained model weights
requirements.txt         # Project dependencies
README.md                # Project documentation
```

## 🧠 Model Architecture

```text
Input (28×28)
      │
Flatten (784)
      │
Linear (784 → 128)
      │
ReLU
      │
Linear (128 → 64)
      │
ReLU
      │
Linear (64 → 10)
      │
Output (Digits 0–9)
```

## ⚙️ Training Configuration

| Parameter     | Value            |
| ------------- | ---------------- |
| Epochs        | 5                |
| Batch Size    | 64               |
| Optimizer     | Adam             |
| Loss Function | CrossEntropyLoss |
| Learning Rate | 0.001            |

## 📊 Results

* **Test Accuracy:** **97.54%**
* Successfully predicts handwritten digits from the MNIST test dataset.

## ▶️ Installation

```bash
git clone https://github.com/2006181/mnist-digit-classifier.git

cd mnist-digit-classifier

pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook MNIST_project.ipynb
```

Run all cells to train the model or use the saved model for inference.

## 📚 Dataset

The project uses the **MNIST Handwritten Digits Dataset**, automatically downloaded using `torchvision.datasets.MNIST`.

* 60,000 Training Images
* 10,000 Test Images
* 10 Output Classes (0–9)

## 🎯 Learning Outcomes

Through this project, I learned:

* Building Neural Networks with PyTorch
* Working with `nn.Module`
* Data preprocessing using `DataLoader`
* Training and evaluation of deep learning models
* Saving and loading trained models

---

⭐ If you found this project useful, consider giving this repository a star!
