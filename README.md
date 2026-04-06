# CatDog_CNN_Classifier

A Convolutional Neural Network (CNN) built with PyTorch to classify images as **Dog 🐶** or **Cat 🐱**.  
The project includes training, validation, and a simple script to test the model on custom images.

---

## 🚀 Features
- CNN model built from scratch using PyTorch
- Training & validation pipeline
- Automatic saving of the best model
- Easy-to-use prediction script
- Demo images included for quick testing

---

## 🧠 Model Details
- **Input Size:** 224 × 224
- **Architecture:**
  - Conv → ReLU → MaxPool
  - Conv → ReLU → MaxPool
  - Conv → ReLU → MaxPool
  - Fully Connected Layer
- **Loss Function:** CrossEntropyLoss  
- **Optimizer:** Adam  

---

## 📊 Results
**After training for 10 epochs:**
- **Validation Accuracy:** 78.17%
---

## 📂 Dataset

The dataset used in this project is the **Dogs vs Cats** image dataset.

You can check it from Kaggle:
👉 https://www.kaggle.com/datasets/bhavikjikadara/dog-and-cat-classification-dataset


---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/Udit-Agrawal-2007/CatDog_CNN_Classifier.git
cd CatDog_CNN_Classifier
```
```
pip install -r requirements.txt
```
---
After Downloading make sure you have `Best_model.pt` file.Then Directly go to the Predict.ipynb file.