# 🧠 Deep Learning Practical Exam – Set B

<p align="center">
  <img src="assets/deep-learning-banner.png" width="90%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Deep%20Learning-TensorFlow-orange?style=for-the-badge&logo=tensorflow&logoColor=white">
  <img src="https://img.shields.io/badge/Computer%20Vision-OpenCV-green?style=for-the-badge&logo=opencv&logoColor=white">
  <img src="https://img.shields.io/badge/NLP-Transformers-purple?style=for-the-badge">
</p>

<p align="center">
  <b>ANN | OpenCV | CNN | LSTM | Transformers</b>
</p>

---

## 📄 Problem Statement

This project demonstrates the practical implementation of Deep Learning techniques using Python. It covers neural network classification, computer vision, image classification, sentiment analysis, and transformer-based NLP.

The objective is to understand the complete workflow of Deep Learning, including data preprocessing, model architecture, training, evaluation, visualization, and performance comparison.

---

## 📂 Project Files

| File / Folder | Description |
|---|---|
| `DeepLearning_Practical_Exam_SetB.ipynb` | Complete practical notebook |
| `data/opencv_images/` | Input images for OpenCV |
| `outputs/plots/` | Model graphs and evaluation plots |
| `outputs/models/` | Trained model files |
| `outputs/opencv/` | Processed image results |
| `outputs/model_comparison.csv` | Model comparison |
| `summary_report.md` | Project summary |
| `requirements.txt` | Dependencies |

---

## 🛠 Tools Used

| Tool | Purpose |
|---|---|
| Python | Programming |
| TensorFlow & Keras | Deep Learning |
| Scikit-learn | Data preprocessing and evaluation |
| OpenCV | Image processing |
| Hugging Face Transformers | NLP |
| NumPy & Pandas | Data handling |
| Matplotlib & Seaborn | Visualization |
| Jupyter Notebook | Development |

---

## 🎬 Project Demo & Visual Results

<p align="center">
  <img src="assets/deep learning.png"
       alt="deep learning"
       width="100%">
</p>

### 🧬 Step 1 – ANN: Breast Cancer Classification

**Dataset:** Breast Cancer Wisconsin  
**Test Accuracy:** 96.49%

<p align="center">
  <img src="outputs/plots/ann_class_distribution.png" width="48%">
  <img src="outputs/plots/ann_training_history.png" width="48%">
</p>

**Model Evaluation:** Confusion Matrix

```text
[[41  1]
 [ 3 69]]
```

🎯 **Insight:** ANN achieved 96.49% test accuracy on the breast cancer dataset.

---

### 🔧 Step 2 – OpenCV: Image Processing

**Images:** Apple, Banana, Car, Dog and Flower

<p align="center">
  <img src="outputs/opencv/all_original_images.png" width="48%">
  <img src="outputs/opencv/contour_images.png" width="48%">
</p>

<p align="center">
  <img src="outputs/opencv/apple_color_histogram.png" width="48%">
  <img src="outputs/opencv/flip_rotation.png" width="48%">
</p>

<p align="center">
  <img src="outputs/opencv/final_5x5_processing_grid.png" width="80%">
</p>

🎯 **Insight:** Image resizing, grayscale conversion, filtering, thresholding, contours, histogram analysis and transformations were implemented using OpenCV.

---

### 📐 Step 3 – CNN: Fashion MNIST Classification

**Training Images:** 20,000  
**Testing Images:** 4,000  
**Test Accuracy:** 88.40%

<p align="center">
  <img src="outputs/plots/cnn_fashion_samples.png" width="48%">
  <img src="outputs/plots/cnn_training_history.png" width="48%">
</p>

<p align="center">
  <img src="outputs/plots/cnn_confusion_matrix.png" width="48%">
  <img src="outputs/plots/cnn_test_predictions.png" width="48%">
</p>

🎯 **Insight:** CNN learns visual features through convolution and pooling layers to classify 10 fashion categories.

---

### 🔵 Step 4 – LSTM: IMDB Sentiment Analysis

**Training Samples:** 10,000  
**Testing Samples:** 5,000  
**Test Accuracy:** 79.96%

<p align="center">
  <img src="outputs/plots/rnn_review_length_distribution.png" width="48%">
  <img src="outputs/plots/rnn_training_history.png" width="48%">
</p>

<p align="center">
  <img src="outputs/plots/rnn_confusion_matrix.png" width="65%">
</p>

🎯 **Insight:** LSTM processes sequential review data and learns contextual patterns for positive and negative sentiment classification.

---

### 🤖 Step 5 – Transformers: NLP

**Sentiment Analysis:** Twitter-RoBERTa  
**Tokenization:** DistilBERT  
**NER:** BERT Base NER

<p align="center">
  <img src="outputs/plots/transformer_sentiment_confidence.png" width="75%">
</p>

🎯 **Insight:** Transformer models use contextual representations to perform sentiment analysis and named entity recognition.

---

## 📊 Model Performance Comparison

| Model | Dataset | Test Accuracy |
|---|---|---:|
| ANN | Breast Cancer | 96.49% |
| CNN | Fashion MNIST | 88.40% |
| LSTM | IMDB Reviews | 79.96% |
| Transformer | Custom Reviews | 100% on 16 positive/negative samples |

*Transformer sample accuracy is not directly comparable with the other models' test accuracies.*

---

## 🔄 Project Workflow

```text
Dataset Collection
       ↓
Data Preprocessing
       ↓
Model Building
       ↓
Model Training
       ↓
Model Evaluation
       ↓
Visualization
       ↓
Performance Comparison
       ↓
Final Report
```

---

## ⚙️ Installation & Setup

```bash
git clone https://github.com/dhorajiyamisri/deep-learning-practical-exam-set-b.git

cd deep-learning-practical-exam-set-b

python -m venv .venv

.venv\Scripts\activate

pip install -r requirements.txt

jupyter notebook
```

Open `DeepLearning_Practical_Exam_SetB.ipynb` and execute the notebook cells in order.

---

## 🎯 Key Learning Outcomes

- Artificial Neural Network classification
- Image processing using OpenCV
- CNN-based image classification
- LSTM-based sentiment analysis
- Transformer-based NLP
- Model evaluation and visualization
- Deep Learning model comparison

---

## 🚀 Future Improvements

- Hyperparameter tuning
- Experiment with advanced CNN architectures
- Compare RNN, GRU and LSTM
- Fine-tune transformer models
- Develop an interactive application

---

## 👩‍💻 Author

**Misari Dhorajiya**

AI & ML with Data Science Student

[GitHub Profile](https://github.com/dhorajiyamisri)

---

<p align="center">
  <b>⭐ Thank You for Visiting My Project! ⭐</b>
</p>
