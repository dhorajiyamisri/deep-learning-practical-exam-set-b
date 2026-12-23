from pathlib import Path

report = """
# Deep Learning Practical Exam – Final Summary Report

## Introduction

This project was completed as part of the Deep Learning Practical Examination.
The main objective was to understand and implement different Deep Learning
techniques using Python and popular machine learning libraries.

Five practical tasks were performed, covering structured data, image
processing, image classification, text classification, and Natural
Language Processing.

## Task 1: ANN – Breast Cancer Classification

An Artificial Neural Network was developed using the Breast Cancer Wisconsin
dataset from Scikit-learn. Data preprocessing included train-test splitting
and StandardScaler normalization. The model used Dense layers, ReLU activation,
Dropout, and a sigmoid output layer.

The model achieved 96.49% test accuracy. Precision, recall, F1-score, and
a confusion matrix were used for evaluation.

## Task 2: OpenCV – Image Processing

Five images were processed using OpenCV. Operations included image loading,
resizing, grayscale conversion, median filtering, Otsu thresholding,
contour detection, histogram visualization, flipping, and rotation.

The processed images and visualizations were saved in the outputs folder.
This task provided practical experience in fundamental computer vision
operations.

## Task 3: CNN – Fashion-MNIST Classification

A Convolutional Neural Network was implemented using Fashion-MNIST.
The dataset was normalized and reshaped before training.

The architecture included Conv2D, MaxPooling2D, Flatten, Dense, and
Dropout layers. The model was trained for eight epochs and achieved
88.40% test accuracy.

## Task 4: RNN/LSTM – IMDB Sentiment Classification

An LSTM model was developed for movie review sentiment classification.
The reviews were converted into integer sequences and padded to a
fixed length of 100.

The model used an Embedding layer, LSTM layer, and sigmoid output layer.
It achieved 79.96% test accuracy.

## Task 5: Transformers – NLP

Hugging Face Transformers were used for sentiment analysis and
Named Entity Recognition. RoBERTa classified 20 e-commerce reviews
into positive, negative, and neutral categories.

All 16 manually labelled clear positive and negative reviews were
correctly classified in this sample. BERT-based NER identified
people, organizations, and locations from five sentences.

Three additional Indian English and Hinglish reviews were also tested.

## Overall Learning and Conclusion

This practical project improved my understanding of ANN, CNN, LSTM,
computer vision, and Transformer architectures. I learned how to
prepare datasets, build models, train neural networks, evaluate
predictions, and visualize results.

The project also demonstrated that different architectures are
suitable for different types of data. Model performance depends on
data quality, preprocessing, architecture, and training settings.

Overall, all five practical tasks were implemented successfully.
The project strengthened my practical knowledge of Deep Learning
and Natural Language Processing using Python.
"""

report_path = Path("summary_report.md")
report_path.write_text(report.strip(), encoding="utf-8")

print("Summary Report Created Successfully!")
print("File:", report_path.resolve())
print("Word Count:", len(report.split()))