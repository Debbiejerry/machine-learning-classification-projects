# Machine Learning Classification Projects
This repository contains three machine learning classification projects implemented in Python. Each project explores different datasets, modelling approaches, and evaluation strategies for supervised learning tasks. The objective of these projects is to explore how different machine learning approaches can learn patterns from multiple data modalities and perform accurate classification.

## Project Objectives 
The primary objectives of this project were to:
* Implement machine learning models for supervised classification tasks
* Understand how model architecture and algorithm choice affect performance
* Experiment with hyperparameter tuning and optimization techniques
* Evaluate model accuracy and generalization across datasets
* Gain practical experience with end-to-end machine learning workflows
* Explore real-time machine learning applications using computer vision

## Datasets 
### Iris Dataset
This project implements a classification model using the Iris dataset, a classic dataset in machine learning used for pattern recognition tasks. It contains measurements of iris flowers across three species:
* Setosa
* Versicolor
* Virginica

The model was trained to classify flower species based on four features:
* Sepal length
* Sepal width
* Petal length
* Petal width

The notebook explores:
* Data exploration and visualization
* Feature correlation analysis
* Model training
* Performance evaluation

This project focuses on applying classification models to structured tabular data and understanding feature relationships.

### CIFAR-10 Dataset
This project focuses on image classification using the CIFAR-10 dataset, which contains 60,000 colour images across 10 object categories such as: Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship, and Truck.

Key aspects of the project include:
* Image preprocessing
* Training an Artificial Neural Network (ANN)
* Evaluating classification accuracy
* Understanding the challenges of image-based learning tasks

This project highlights the application of neural networks for computer vision problems.

### Real-Time Human Pose Classification
This project builds a real-time human pose classification system using MediaPipe for pose detection and machine learning models for classification.

The system:
* Detects human body landmarks from webcam input
* Converts pose landmarks into feature vectors
* Classifies poses such as arms up and arms down, etc.

Multiple classifiers were trained and compared, including:
* Logistic Regression
* Random Forest
* Support Vector Machine

The project demonstrates:
* Dataset creation from real-time sensor data
* Feature engineering from pose landmarks
* Real-time prediction using trained models

### Technologies Used
* Python
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* MediaPipe
* OpenCV

### Results 
The trained models successfully performed classification tasks across different data modalities:
* The Iris dataset model achieved accurate classification of flower species using structured numerical features.
* The CIFAR-10 model demonstrated how neural networks can learn visual patterns and categorize images into object classes.
* The pose classification system successfully detected human body landmarks and classified poses in real time using webcam input.
