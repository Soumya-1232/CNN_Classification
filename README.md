🐱🐶 Cat vs Dog Image Classification using CNN
📌 Project Overview

This project implements a Convolutional Neural Network (CNN) using TensorFlow and Keras to classify images as either Cat or Dog.
The model is trained on image data stored in CSV files and uses data augmentation to improve performance and reduce overfitting.

🧠 Model Description

The CNN model consists of:

Convolutional layers for feature extraction

MaxPooling layers for dimensionality reduction

Dropout layers to prevent overfitting

Fully connected (Dense) layers for classification

Sigmoid activation for binary classification

📂 Dataset Structure

The dataset is stored in CSV format:

File Name	Description
input.csv	Training images
labels.csv	Training labels (0 = Dog, 1 = Cat)
input_test.csv	Testing images
labels_test.csv	Testing labels

Each image is reshaped to 100 × 100 × 3 (RGB).

⚙️ Requirements

Install the required libraries before running the code:

pip install numpy matplotlib tensorflow

🚀 Steps Performed in the Code
1. Import Libraries

Uses NumPy, Matplotlib, TensorFlow/Keras, and random utilities.

2. Load Dataset

Reads image and label data from CSV files using numpy.loadtxt.

3. Data Preprocessing

Reshapes images to (100, 100, 3)

Normalizes pixel values (0–255 → 0–1)

4. Data Augmentation

Applies:

Rotation

Width & height shifting

Zooming

Horizontal flipping

This improves generalization.

5. Model Architecture
Conv2D → MaxPooling → Dropout
Conv2D → MaxPooling → Dropout
Conv2D → MaxPooling → Dropout
Flatten
Dense → Dropout
Dense (Sigmoid)

6. Compilation

Loss Function: Binary Crossentropy

Optimizer: Adam

Metric: Accuracy

7. Training

The model is trained for 30 epochs using augmented data.

8. Evaluation

Evaluates performance on the test dataset.

9. Prediction

Randomly selects a test image

Predicts whether it is a Cat or Dog

Displays the image and prediction

10. Model Saving

The trained model is saved as:

model.h5

📊 Output

Displays sample training and testing images

Prints model accuracy

Shows predicted label (Cat or Dog)

🏁 Final Output Example
The model prediction is cat
our model is saved

📌 Notes

Label encoding:

0 → Dog

1 → Cat

Best suited for binary image classification

Can be extended to multi-class classification

📚 Technologies Used

Python

TensorFlow / Keras

NumPy

Matplotlib
