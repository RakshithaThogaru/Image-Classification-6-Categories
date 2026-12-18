# Image Classification into 6 Categories

## Project Overview
This project focuses on developing a deep learning model to classify images into six predefined categories using Convolutional Neural Networks (CNN) and Transfer Learning.

The main objective is to build an image classification system that can automatically identify the category of an input image.

## Project Details
- **Project Name:** Image Classification into 6 Categories
- **Project Code:** PRAICP-1005
- **Domain:** Data Science / Deep Learning
- **Task:** Multi-class Image Classification
- **Number of Classes:** 6

## Dataset
The dataset contains 14,009 images after duplicate removal.

| Dataset Split | Number of Images |
|---|---:|
| Training | 9,806 |
| Validation | 2,101 |
| Testing | 2,102 |
| **Total** | **14,009** |

## Data Preprocessing
- Image loading and exploration
- Duplicate image detection and removal
- Image resizing and normalization
- Stratified training, validation, and testing split
- Image augmentation for model experimentation

## Models Implemented
Three deep learning models were developed and evaluated:

1. **Baseline CNN:** A Convolutional Neural Network developed to learn image features and classify images.
2. **Augmented CNN:** A CNN model trained with image augmentation techniques to improve generalization.
3. **MobileNetV2:** A transfer learning approach using a pretrained model for image feature extraction and classification.

## Model Performance

| Model | Validation Accuracy | Test Accuracy |
|---|---:|---:|
| Baseline CNN | 87.10% | 86.73% |
| Augmented CNN | 85.01% | 83.11% |
| MobileNetV2 | **90.00%** | **89.34%** |

**Best Model:** MobileNetV2

**Test Macro F1-score:** 0.8957

## Technologies Used
- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Dataset collection and exploration
2. Data cleaning and duplicate removal
3. Image preprocessing
4. Dataset splitting
5. CNN model development
6. Image augmentation
7. MobileNetV2 transfer learning
8. Model evaluation and comparison
9. Final model selection and saving

## Conclusion
MobileNetV2 achieved the best performance among the three implemented models, with 90% validation accuracy and 89.34% test accuracy. Based on the evaluation results, MobileNetV2 was selected as the final model.

The trained model was saved as `best_image_classifier.keras` for future image classification predictions.

## Author
**Rakshitha Thogaru**

Data Science | Machine Learning | Deep Learning

