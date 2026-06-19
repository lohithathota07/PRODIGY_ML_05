Food Image Classification using CNN

Overview

This project implements a Convolutional Neural Network (CNN) to classify food images into 11 different categories using the Food-11 dataset. The model is trained to recognize various food types and demonstrates the application of deep learning in image classification.

Dataset

- Dataset: Food-11 Image Dataset
- Classes: 11 food categories
- Training Images: 9,866
- Validation Images: 3,430
- Test Images: 3,347

Download the dataset from Kaggle and extract it into the "dataset" folder.

Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn

Project Structure

PRODIGY_ML_05/
├── dataset/
├── food_classifier.py
├── requirements.txt
├── README.md
└── .gitignore

Model Architecture

- Convolutional Neural Network (CNN)
- Three Convolutional layers with Max Pooling
- Dense layer with Dropout
- Softmax output layer for multi-class classification

Results

- Training Accuracy: 68.10%
- Validation Accuracy: 51.43%
- Test Accuracy: 55.75%

The model achieved satisfactory performance in classifying food images across 11 categories.

How to Run

1. Install dependencies:

pip install -r requirements.txt

2. Run the model:

python food_classifier.py

Output

- Training and validation accuracy graph
- Test accuracy score
- Food category predictions
