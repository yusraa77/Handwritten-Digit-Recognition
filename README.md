# Handwritten Digit Recognition using CNN

## Project Overview
This project focuses on recognizing handwritten digits (0–9) using a Convolutional Neural Network (CNN). It uses the MNIST dataset, which contains 70,000 grayscale images of handwritten digits.

## Dataset
- Dataset: MNIST
- Training images: 60,000
- Testing images: 10,000
- Image dimensions: 28 × 28 pixels
- Classes: 10 digits (0–9)

## Technologies Used
- Python
- TensorFlow and Keras
- NumPy
- Matplotlib
- Scikit-learn
- Seaborn
- Google Colab

## Model Architecture
The CNN model includes:
- Convolutional layers for feature extraction.
- Max Pooling layers for dimensionality reduction.
- Flatten layer to convert feature maps into a vector.
- Dense layer for classification.
- Dropout layer to help reduce overfitting.
- Softmax output layer for digit classification.

## Project Workflow
1. Load the MNIST dataset.
2. Preprocess and normalize the images.
3. Build the CNN model.
4. Compile and train the model.
5. Evaluate model performance.
6. Generate predictions and a confusion matrix.
7. Save the trained model.

## Project Files
- `Handwritten_Digit_Recognition_CNN.ipynb`: Jupyter Notebook containing the implementation.
- `handwritten_digit_cnn.keras`: Saved trained CNN model.

## Results
The model achieved approximately 99% validation accuracy during training. Performance was also evaluated using test data, a confusion matrix, and a classification report.

## Author
Yusraa Alahmari
## Results and Visualizations

### Training Accuracy and Loss
![Training Results](training_results.png)

### Confusion Matrix
![Confusion Matrix](confusion_matrix.png)
