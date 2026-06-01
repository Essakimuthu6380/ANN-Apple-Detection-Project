# APPLE FRUIT CLASSIFICATION USING ARTIFICIAL NEURAL NETWORK (ANN)

## ABSTRACT

Artificial Intelligence and Machine Learning have become important technologies in image classification and object recognition. This project focuses on classifying images into two categories: Apple and Not Apple using an Artificial Neural Network (ANN).

The system collects image data, preprocesses the images by resizing and normalization, and trains an ANN model to learn image features. The trained model can classify real-time webcam images as Apple or Not Apple. This project demonstrates the practical application of deep learning techniques in image recognition systems.

---

# CHAPTER 1: INTRODUCTION

Image classification is one of the most common applications of Artificial Intelligence. It enables computers to recognize and categorize objects from digital images.

In this project, an Artificial Neural Network (ANN) is used to classify fruit images into Apple and Not Apple categories. The model is trained using labeled image datasets and later tested using real-time webcam input.

### 1.1 OBJECTIVE

* To develop an image classification system.
* To classify Apple and Not Apple images.
* To understand ANN architecture and training.
* To perform image preprocessing techniques.
* To implement real-time object recognition.

### 1.2 PROPOSED SYSTEM

The proposed system:

* Collects Apple and Not Apple images.
* Resizes images to a fixed dimension.
* Converts images into numerical arrays.
* Trains an ANN model.
* Predicts object category using webcam input.

Advantages:

* Easy to implement.
* Fast prediction.
* Real-time detection.
* High classification accuracy.

---

# CHAPTER 2: LITERATURE SURVEY

### 2.1 RELATED WORK

Image classification has been widely used in:

* Fruit quality inspection
* Medical image analysis
* Face recognition
* Traffic sign detection
* Agricultural monitoring

Researchers have applied Neural Networks and Deep Learning models to improve image recognition accuracy.

---

# CHAPTER 3: METHODOLOGY

## 3.1 SYSTEM REQUIREMENTS

### 3.1.1 HARDWARE REQUIREMENTS

* Processor: Intel i3 or above
* RAM: 4 GB minimum
* Hard Disk: 20 GB
* Webcam

### 3.1.2 SOFTWARE REQUIREMENTS

* Operating System: Windows/Linux
* Programming Language: Python
* IDE: Jupyter Notebook / VS Code
* Libraries:

  * OpenCV
  * NumPy
  * TensorFlow
  * Keras

---

## 3.2 DATA COLLECTION

The dataset consists of two folders:

* Apple
* NotApple

Images are collected and stored in separate directories for training.

---

## 3.3 DATA PREPROCESSING

Steps performed:

1. Read image using OpenCV.
2. Resize image to 64 × 64 pixels.
3. Normalize pixel values between 0 and 1.
4. Convert images into NumPy arrays.
5. Flatten image data for ANN input.

---

## 3.4 ANN MODEL ARCHITECTURE

Input Layer:

* 64 × 64 × 3 image pixels

Hidden Layers:

* Dense(256, ReLU)
* Dense(128, ReLU)
* Dense(64, ReLU)

Output Layer:

* Dense(1, Sigmoid)

Activation Functions:

* ReLU
* Sigmoid

Optimizer:

* Adam

Loss Function:

* Binary Cross Entropy

---

## 3.5 ALGORITHM

Step 1: Load dataset

Step 2: Resize images

Step 3: Normalize pixel values

Step 4: Convert images into arrays

Step 5: Flatten image data

Step 6: Train ANN model

Step 7: Save trained model

Step 8: Load model for prediction

Step 9: Capture webcam image

Step 10: Predict Apple or Not Apple

Step 11: Display result

Step 12: Stop

---

## 3.6 MODULES

### 1. Data Collection Module

* Loads image dataset
* Organizes image categories

### 2. Image Processing Module

* Reads images
* Resizes images
* Normalizes pixel values

### 3. Training Module

* Creates ANN model
* Trains model using dataset

### 4. Prediction Module

* Loads saved model
* Predicts image category

### 5. Real-Time Detection Module

* Uses webcam
* Displays classification result

---

## 3.7 SYSTEM ARCHITECTURE

Dataset
↓
Image Preprocessing
↓
Feature Extraction
↓
ANN Training
↓
Model Saving
↓
Real-Time Webcam Input
↓
Prediction Output

---

# CHAPTER 4: RESULTS AND DISCUSSION

## 4.1 FUNCTIONAL REQUIREMENTS

* Read image dataset
* Train ANN model
* Save trained model
* Detect Apple in real time
* Display prediction result

## 4.2 NON-FUNCTIONAL REQUIREMENTS

* High Accuracy
* Fast Prediction
* User Friendly
* Reliable Performance

## 4.3 SAMPLE OUTPUT

Input:
Apple Image

Output:
Prediction: Apple

Confidence: 98%

Input:
Other Object

Output:
Prediction: Not Apple

Confidence: 95%

---

# CHAPTER 5: CONCLUSION

The project successfully classifies Apple and Not Apple images using Artificial Neural Networks. The model learns image patterns from the dataset and performs real-time predictions through a webcam. This project demonstrates the effectiveness of ANN in image classification tasks.

---

# FUTURE ENHANCEMENTS

* Multi-fruit classification
* Mobile application integration
* CNN-based deep learning model
* Cloud deployment
* Higher-resolution image support

---

# REFERENCES

1. TensorFlow Documentation
2. Keras Documentation
3. OpenCV Documentation
4. Deep Learning with Python
5. Artificial Neural Networks Research Papers

---

# APPENDIX A: SOURCE CODE

```python
model = Sequential([
    Dense(256, activation='relu', input_shape=(X.shape[1],)),
    Dense(128, activation='relu'),
    Dense(64, activation='relu'),
    Dense(1, activation='sigmoid')
])

model.compile(
    optimizer='adam',
    loss='binary_crossentropy',
    metrics=['accuracy']
)

model.fit(X, y, epochs=10, batch_size=32)
```

# APPENDIX B: SCREENSHOTS

1. Dataset Folder Structure
2. Image Preprocessing Output
3. ANN Training Accuracy
4. Saved Model
5. Real-Time Webcam Detection
