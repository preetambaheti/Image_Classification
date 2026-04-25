# CNN for Image Classification (CIFAR-10)

## 📌 Overview

This project implements a **Convolutional Neural Network (CNN)** using **PyTorch** to perform image classification on the **CIFAR-10 dataset**.
The model is trained to classify images into 10 different categories such as airplanes, cars, birds, cats, etc.

---

## 🚀 Features

* Custom CNN architecture built using PyTorch
* Training and evaluation pipeline
* Data preprocessing using normalization
* Accuracy evaluation on test dataset
* Clean and modular implementation

---

## 🧠 Model Architecture

The CNN consists of:

* **3 Convolutional Layers**

  * Conv2D → ReLU → MaxPooling
* Increasing depth:

  * 3 → 32 → 64 → 128 channels
* Fully connected layers for classification

---

## 📂 Dataset

* Dataset used: **CIFAR-10**
* Contains:

  * 60,000 color images (32x32)
  * 10 classes
* Automatically downloaded using `torchvision.datasets`

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/cnn-cifar10.git
cd cnn-cifar10
```

### 2. Install dependencies

```bash
pip install torch torchvision
```

---

## ▶️ Usage

Run the notebook:

```bash
jupyter notebook CNN_for_CIFAR10.ipynb
```

---

## 🔄 Training Details

* Loss Function: `CrossEntropyLoss`
* Optimizer: `Adam`
* Batch Size: `64`
* Epochs: `10`

---

## 📊 Results

After training, the model is evaluated on the test dataset:

* Outputs classification accuracy
* Uses `torch.no_grad()` for efficient evaluation

---

## 📌 Project Workflow

1. Load and preprocess CIFAR-10 dataset
2. Create DataLoaders
3. Define CNN architecture
4. Train model
5. Evaluate performance

---

## 🛠️ Technologies Used

* Python
* PyTorch
* Torchvision
* Jupyter Notebook

---

## 📈 Future Improvements

* Add dropout and batch normalization
* Hyperparameter tuning
* Use GPU acceleration
* Implement deeper architectures (ResNet, VGG)

---

## 🤝 Contributing

Feel free to fork the repository and submit pull requests for improvements.

---

## 📜 License

This project is open-source and available under the MIT License.

---
