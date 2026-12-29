# Chest-Disease-Detection-and-Classification-Using-X-Ray
A Deep Learning-based Chest Disease Detection and Classification system using Chest X-ray images. The model classifies X-ray images into four categories: Bacterial Pneumonia, Viral Pneumonia, COVID-19, and Normal using Convolutional Neural Networks (CNN).
# Chest Disease Detection and Classification Using X-Ray Images

## Project Overview

This project focuses on developing a Machine Learning and Deep Learning-based system to detect and classify chest diseases using Chest X-ray images.

The system uses **Convolutional Neural Networks (CNN)** to analyze X-ray images, extract important features, and classify them into four different categories:

1. Bacterial Pneumonia
2. Viral Pneumonia
3. COVID-19
4. Normal

The primary objective of this project is to explore the application of deep learning in medical image analysis and assist in the preliminary identification of chest-related diseases.

## Objectives

- Develop a deep learning model for chest disease detection and classification.
- Analyze Chest X-ray images using image processing techniques.
- Apply CNN architectures for automated feature extraction.
- Classify X-ray images into four disease categories.
- Evaluate model performance using appropriate classification metrics.

## Technologies Used

- Programming Language:** Python
- Deep Learning:** TensorFlow, Keras
- Machine Learning:** Scikit-learn
- Data Processing:** NumPy, Pandas
- Image Processing:** OpenCV, PIL
- Data Visualization:** Matplotlib, Seaborn
- Development Environment:** Jupyter Notebook / Google Colab

## Disease Classification

| Category | Description |

| Bacterial Pneumonia | Identifies X-ray patterns associated with bacterial pneumonia |
| Viral Pneumonia | Identifies X-ray patterns associated with viral pneumonia |
| COVID-19 | Identifies X-ray patterns associated with COVID-19 |
| Normal | Classifies X-ray images without the targeted abnormalities |

## Project Workflow

1. **Dataset Collection:** Collect and organize labeled Chest X-ray images into four categories.
2. **Data Preprocessing:** Resize, normalize, and prepare images for model training.
3. **Data Augmentation:** Apply image augmentation techniques to improve model generalization.
4. **Model Development:** Build and train a CNN-based deep learning model.
5. **Feature Extraction:** Extract relevant image features through convolutional and pooling layers.
6. **Classification:** Predict one of the four target categories.
7. **Model Evaluation:** Evaluate performance using accuracy, precision, recall, F1-score, and a confusion matrix.

## Model Evaluation

The model was evaluated using a confusion matrix containing 445 samples.

- Reported classification accuracy: 87%.
- Additional evaluation included class-wise performance analysis.

## Key Highlights

- Developed a CNN-based medical image classification model.
- Implemented image preprocessing and augmentation techniques.
- Classified Chest X-ray images into four categories.
- Applied deep learning techniques for automated medical image analysis.

## Future Improvements

- Experiment with transfer learning architectures such as ResNet50 and EfficientNet.
- Improve classification performance using larger and more diverse datasets.
- Develop a user-friendly web application using Streamlit.

## Disclaimer

This project is developed for academic and educational purposes only. It is not intended to replace professional medical diagnosis or clinical evaluation.

## Author

**Ajay Pawar**

B.Tech Graduate, MNNIT Allahabad (2024)

**Areas of Interest:** Data Science, Machine Learning, Deep Learning, and Data Analytics.
