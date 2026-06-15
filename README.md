# 🐱🐶 Cat vs. Dog Image Classifier

A deep learning project that builds a Convolutional Neural Network (CNN) from scratch to classify images as either a cat or a dog. 

This project demonstrates the foundational steps of computer vision, from raw image preprocessing to training a binary classification model.

## 🛠️ Tech Stack
* **OpenCV:** Used for reading, converting to grayscale, and uniformly resizing raw image data.
* **TensorFlow / Keras:** Used to build, compile, and train the Convolutional Neural Network (Sequential API).
* **NumPy:** Used for array manipulation and reshaping data for the neural network.
* **Python:** Core programming language.

## 🧠 Model Architecture
The model is a Sequential CNN featuring:
* 2 Convolutional Layers (64 nodes, 3x3 kernel, ReLU activation)
* 2 Max Pooling Layers (2x2 pool size)
* 1 Flatten Layer
* 1 Dense Hidden Layer (64 nodes, ReLU) with Dropout (0.5) to prevent overfitting
* 1 Output Layer (Sigmoid activation for binary classification)

## 📁 Dataset Instructions
To keep this repository lightweight, the raw image data is not included. To run this notebook locally, you will need to download the dataset:

1. Download the famous "Dogs vs. Cats" dataset from [Kaggle](https://www.kaggle.com/c/dogs-vs-cats/data).
2. Extract the archive.

## 🚀 How to Run
1. Clone this repository or download the `.ipynb` file.
2. Ensure you have the required libraries installed:
   ```bash
   pip install opencv-python tensorflow numpy
