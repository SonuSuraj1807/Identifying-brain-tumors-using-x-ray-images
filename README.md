🧠 Identifying Brain Tumor Using X-Ray Images

A Deep Learning–Based Brain Tumor Detection & Segmentation System

📌 Overview

This project uses Convolutional Neural Networks (CNN) to automatically detect and segment brain tumors from X-ray images. It provides a complete pipeline including dataset upload, preprocessing, feature extraction, CNN model training, prediction, segmentation, edge detection, and visualization.

The project includes a Tkinter-based GUI for easy interaction.

🚀 Features
✔ Dataset Upload

Upload your “yes” (tumor) and “no” (normal) X-ray image folders.

✔ Dataset Preprocessing

Converts images to grayscale

Resizes images uniformly

Normalizes pixel values

Extracts features for CNN input

✔ CNN Training

Builds a CNN model using Keras

Trains on preprocessed images

Achieves high accuracy (approx. 96%)

✔ Tumor Classification

Classifies input X-ray as Tumor Detected or No Tumor

Shows classification result on the image

✔ Tumor Segmentation

For tumor-positive cases:

Creates a segmentation mask

Applies edge detection

Visualizes tumor boundaries

✔ Accuracy Graph

Displays training accuracy & loss curve.

📁 Project Structure
Identifying-Brain-Tumor-Xray/
│
├── Model/
│   ├── model.json
│   ├── model_weights.h5
│   ├── segmented_model.json
│   ├── segmented_weights.h5
│   ├── history.pckl
│
├── dataset/
│   ├── yes/
│   ├── no/
│
├── BrainTumor.py
├── run.bat
└── README.md

🛠 Technologies Used
Component	Technology
Programming	Python
Deep Learning	Keras, TensorFlow
Image Processing	OpenCV
GUI	Tkinter
ML Utils	NumPy, Scikit-Learn
Visualization	Matplotlib
🔧 Installation & Setup
1️⃣ Install Required Libraries
pip install numpy opencv-python keras tensorflow scikit-learn matplotlib imutils

2️⃣ Run the Application
python BrainTumor.py


or simply double-click:

run.bat

📊 Working Modules
1. Dataset Upload

Select folder containing:

/yes    → tumor images  
/no     → normal images

2. Data Preprocessing

Resizing → 128×128

Normalization (Otsu thresholding)

Feature extraction

3. CNN Model Training

Architecture highlights:

2 Convolution layers

MaxPooling

Fully connected dense layers

Softmax output

4. Brain Tumor Prediction

Displays:

Tumor detected / not detected

Segmented tumor image

Edge-detected tumor outline

5. Accuracy Graph

Plots training loss & accuracy.

📸 Sample Outputs

✔ Tumor detected
✔ Segmentation mask generated
✔ Tumor edges highlighted
✔ Accuracy graph displayed

(Insert screenshot images here if needed.)

📂 Dataset

The model expects the following structure:

dataset/
│── yes/  (images with tumor)
│── no/   (images without tumor)

🧪 Testing

The system includes:

Module testing

Integration testing

Acceptance testing

Ensures that all major operations (upload, preprocess, train, classify, segment) execute without failure.

✅ Conclusion

This project delivers an automated pipeline for brain tumor analysis using X-ray images. The CNN model performs tumor detection with high accuracy and aids in medical diagnosis by providing segmentation and edge-based visualization.
