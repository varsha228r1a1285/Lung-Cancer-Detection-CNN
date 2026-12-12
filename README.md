 # LUNG CANCER DETECTION USING CONVOLUTIONAL NEURAL NETWORKS (CNN)

1. Project Title

   Lung Cancer Detection Using InceptionV3 and Vision Transformer (ViT).


 2. Project Objective

     The main objective of this project is to develop a deep learning-based web application that analyses lung images and 
       classifies them into three categories: Benign, Malignant, and Normal.

     The application aims to demonstrate how deep learning techniques can assist in medical image classification.

3. Technologies Used

- Programming Language:** Python
- Web Framework:** Django
- Deep Learning:** TensorFlow and Keras
- Model Architecture:** InceptionV3 and Vision Transformer (ViT)
- Image Processing:** Keras Image Processing
- Numerical Processing:** NumPy
- Frontend:** HTML and CSS
- Database:** Django-supported database for storing prediction history

 4. Dataset Information

  The project uses lung medical image data for image classification.

  The dataset contains three classification categories:

- Benign
- Malignant
- Normal

The images are resized to 224 × 224 pixels before being passed to the trained model.

*Note: Add the original dataset name and source link if available.*

 5. Methodology

The project follows these steps:

1. Image Upload:** Users upload lung images through the Django web application.

2. Image Preprocessing:** Uploaded images are resized to 224 × 224 pixels and converted into numerical arrays.

3. Normalization:** Pixel values are normalized by dividing them by 255.

4. Model Prediction:** The preprocessed image is passed to the trained deep learning model.

5. Classification:** The model predicts one of three classes: Benign, Malignant, or Normal.

6. Confidence Score:** The application displays the model's prediction confidence.

7. Prediction History:** Prediction results are stored in the database for future reference.

8. Data Visualization:** The application provides analytics based on previously stored predictions.

 6. Results

The developed application provides:

- Classification of uploaded lung images into three categories.
- Prediction confidence percentage.
- User-specific prediction history.
- Analytics and visualization of prediction records.

The application demonstrates the use of deep learning and web development in medical image classification.

*Note: Actual model accuracy and evaluation metrics should be added after testing the trained model.*

 7. Project Features

- User-based access to prediction functionality.
- Lung image upload.
- Automated image classification.
- Prediction confidence display.
- Prediction history management.
- Data visualization and analytics.

 8. Disclaimer

This project is developed for academic and educational purposes. Its predictions are not intended to replace professional medical diagnosis.
