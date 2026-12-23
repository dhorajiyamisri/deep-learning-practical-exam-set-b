# 🧠 Deep Learning Practical Exam – Set B

<p align="center">
  <img src="assets/deep-learning-banner.png" alt="Deep Learning Practical Exam Banner" width="100%">
</p>

<h3 align="center">ANN • OpenCV • CNN • RNN / LSTM • Transformers</h3>

<p align="center">
  A complete hands-on Deep Learning practical project covering neural networks, computer vision, sequence modeling, and transformer-based NLP.
</p>

---

## 📌 Problem Statement

The objective of this practical examination is to understand and implement different Deep Learning concepts through real-world datasets and hands-on experiments.

This project covers six major areas, starting from Artificial Neural Networks (ANN) and image processing using OpenCV to Convolutional Neural Networks (CNN), Recurrent Neural Networks (RNN), LSTM, and Transformer-based Natural Language Processing (NLP).

The project also includes model evaluation, visualization, performance comparison, and practical observations.

---

## 📂 Project Files

| File / Folder | Description |
|---|---|
| `DeepLearning_Practical_Exam_SetB.ipynb` | Main practical notebook containing all tasks |
| `data/` | Input images and dataset-related files |
| `data/opencv_images/` | Images used for OpenCV operations |
| `outputs/` | Generated outputs and experiment results |
| `outputs/plots/` | Training graphs and evaluation visualizations |
| `outputs/models/` | Saved ANN, CNN, and LSTM models |
| `outputs/opencv/` | Processed images and OpenCV visualizations |
| `outputs/model_comparison.csv` | Model performance comparison |
| `summary_report.md` | Overall practical examination report |
| `requirements.txt` | Python dependencies |

---

## 🛠️ Tools & Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | TensorFlow, Keras |
| Machine Learning | Scikit-learn |
| Computer Vision | OpenCV |
| NLP | Hugging Face Transformers |
| Data Processing | NumPy, Pandas |
| Visualization | Matplotlib, Seaborn |
| Model Evaluation | Confusion Matrix, Classification Report |
| Development Environment | Jupyter Notebook, VS Code |

---

# 🚀 Practical Implementation

## 1️⃣ Artificial Neural Network (ANN) – Breast Cancer Classification

### 🎯 Objective
Build an Artificial Neural Network to classify breast cancer cases into Malignant and Benign categories.

### 📊 Dataset
- Dataset: Breast Cancer Wisconsin Dataset
- Total Samples: 569
- Features: 30
- Target Classes: Malignant and Benign

### ⚙️ Implementation
1. Load the breast cancer dataset.
2. Explore dataset shape, features, and class distribution.
3. Check missing values.
4. Split data into training and testing sets.
5. Apply StandardScaler.
6. Build an ANN using Dense and Dropout layers.
7. Train the model using Adam optimizer.
8. Evaluate model performance.

### 🧠 Model Architecture
- Input Layer: 30 Features
- Hidden Layer 1: 32 Neurons – ReLU
- Dropout: 0.3
- Hidden Layer 2: 16 Neurons – ReLU
- Output Layer: 1 Neuron – Sigmoid

### 📈 Results

| Evaluation Metric | Result |
|---|---:|
| Test Accuracy | 96.49% |
| True Negative | 41 |
| False Positive | 1 |
| False Negative | 3 |
| True Positive | 69 |

**Key Insight:** The ANN model achieved 96.49% test accuracy and performed well in distinguishing malignant and benign cases.

---

## 2️⃣ Computer Vision using OpenCV

### 🎯 Objective
Perform image processing and computer vision operations using OpenCV.

### 🖼️ Images Used
- Apple
- Banana
- Car
- Dog
- Flower

### ⚙️ Implementation
1. Load images using OpenCV.
2. Convert BGR images into RGB.
3. Display image properties.
4. Resize images to 200 × 200.
5. Convert images into grayscale.
6. Apply Median Blur.
7. Perform Otsu Thresholding.
8. Detect contours.
9. Draw contours on images.
10. Generate color histograms.
11. Perform image flipping and rotation.
12. Create a 5 × 5 image processing visualization.

### 📁 Generated Outputs
- Original Images
- Contour Detection
- Apple Color Histogram
- Flip and Rotation
- Final Image Processing Grid

**Key Insight:** OpenCV provides useful image processing techniques for image transformation, noise reduction, thresholding, and contour detection.

---

## 3️⃣ Convolutional Neural Network (CNN) – Fashion MNIST Classification

### 🎯 Objective
Build a CNN model to classify fashion images into different clothing categories.

### 📊 Dataset
- Dataset: Fashion MNIST
- Training Images: 20,000
- Testing Images: 4,000
- Image Size: 28 × 28
- Total Classes: 10

### 👕 Classes
1. T-shirt/top
2. Trouser
3. Pullover
4. Dress
5. Coat
6. Sandal
7. Shirt
8. Sneaker
9. Bag
10. Ankle boot

### ⚙️ Implementation
1. Load Fashion MNIST dataset.
2. Select training and testing samples.
3. Normalize pixel values.
4. Reshape images for CNN input.
5. Build convolutional layers.
6. Apply MaxPooling.
7. Add Flatten and Dense layers.
8. Train the CNN model.
9. Evaluate test accuracy.
10. Visualize predictions and confusion matrix.

### 🧠 CNN Architecture
- Conv2D – 32 Filters
- MaxPooling2D
- Conv2D – 64 Filters
- MaxPooling2D
- Flatten
- Dense – 128 Neurons
- Dropout – 0.3
- Output – 10 Classes

### 📈 Results

| Evaluation Metric | Result |
|---|---:|
| Test Accuracy | 88.40% |
| Training Epochs | 8 |
| Batch Size | 64 |

**Key Insight:** CNN automatically learns image features and helps classify clothing images effectively.

---

## 4️⃣ RNN / LSTM – IMDB Sentiment Analysis

### 🎯 Objective
Use an LSTM-based neural network to classify movie reviews as positive or negative.

### 📊 Dataset
- Dataset: IMDB Movie Reviews
- Training Samples: 10,000
- Testing Samples: 5,000
- Vocabulary Size: 10,000
- Maximum Sequence Length: 100

### ⚙️ Implementation
1. Load the IMDB dataset.
2. Preprocess movie review sequences.
3. Apply padding.
4. Create an Embedding layer.
5. Build an LSTM network.
6. Add a Sigmoid output layer.
7. Train the model.
8. Evaluate predictions.
9. Generate a confusion matrix and classification report.

### 🧠 Model Architecture
- Embedding Layer: 10,000 × 32
- LSTM Layer: 32 Units
- Dense Output: 1 Neuron – Sigmoid

### 📈 Results

| Evaluation Metric | Result |
|---|---:|
| Test Accuracy | 79.96% |
| Training Epochs | 5 |
| Batch Size | 64 |

**Key Insight:** LSTM can learn sequential information from text and use context to predict the sentiment of movie reviews.

---

## 5️⃣ Transformers – NLP Tasks

### 🎯 Objective
Explore transformer-based models for sentiment analysis and Named Entity Recognition (NER).

### ⚙️ Implementation

**A. Tokenization**
- Load DistilBERT tokenizer.
- Convert text into tokens.
- Generate token IDs and attention masks.

**B. Sentiment Analysis**
- Model: `cardiffnlp/twitter-roberta-base-sentiment-latest`
- Predict positive, negative, and neutral sentiment.
- Analyze confidence scores.
- Test custom e-commerce reviews.

**C. Named Entity Recognition**
- Model: `dslim/bert-base-NER`
- Identify people, organizations, and locations.
- Extract named entities from sample sentences.

### 📊 Sentiment Categories

| Label | Meaning |
|---|---|
| Positive | Positive customer opinion |
| Negative | Negative customer opinion |
| Neutral | Neither clearly positive nor negative |

### 🎯 Key Insight
Transformer models use contextual information and attention mechanisms to understand text and perform advanced NLP tasks.

---

## 6️⃣ Model Comparison & Overall Analysis

The final task compares the implemented Deep Learning models and summarizes their performance.

### 📊 Model Performance Summary

| Model | Dataset | Test Accuracy |
|---|---|---:|
| ANN | Breast Cancer | 96.49% |
| CNN | Fashion MNIST | 88.40% |
| LSTM | IMDB Reviews | 79.96% |
| Transformer | Custom Reviews | 100% on evaluated positive/negative samples |

*Note: Transformer sample accuracy is based on the 16 clearly positive/negative reviews in the custom 20-review dataset. It is not directly comparable with the test accuracies of the other models.*

### 🧠 Overall Learning Outcomes

- Understood ANN architecture and classification.
- Practiced image processing using OpenCV.
- Learned CNN-based image classification.
- Understood sequential data processing using LSTM.
- Explored tokenization and transformer-based NLP.
- Learned model evaluation and visualization.
- Compared different Deep Learning approaches.

---

## 🔄 Project Workflow

```text
Dataset Collection
        ↓
Data Exploration & Preprocessing
        ↓
Model Building
        ↓
Model Training
        ↓
Model Evaluation
        ↓
Visualization & Analysis
        ↓
Model Comparison
        ↓
Final Report
```

---

## ⚙️ Installation & Setup

### 1. Clone Repository

```bash
git clone https://github.com/dhorajiyamisri/deep-learning-practical-exam-set-b.git
```

### 2. Navigate to Project Folder

```bash
cd deep-learning-practical-exam-set-b
```

### 3. Create Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate Environment (Windows)

```bash
.venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Open Jupyter Notebook

```bash
jupyter notebook
```

Open `DeepLearning_Practical_Exam_SetB.ipynb` and run the notebook cells in order.

---

## 📁 Output & Visualizations

All generated model files, processed images, graphs, and comparison results are organized inside the `outputs/` directory.

Important outputs include:
- ANN Training History
- ANN Confusion Matrix
- OpenCV Image Processing Results
- CNN Training History
- CNN Confusion Matrix
- CNN Prediction Visualization
- LSTM Training History
- LSTM Confusion Matrix
- Transformer Sentiment Confidence Plot
- Model Comparison CSV

---

## 🔮 Future Improvements

- Improve model accuracy through hyperparameter tuning.
- Experiment with additional CNN architectures.
- Compare SimpleRNN, GRU, and LSTM models.
- Fine-tune transformer models on a larger dataset.
- Build an interactive Deep Learning application.
- Deploy trained models using Streamlit.

---

## 👩‍💻 Author

**Misari Dhorajiya**

AI & ML with Data Science Student

- GitHub: [@dhorajiyamisri](https://github.com/dhorajiyamisri)

---

## ⭐ Acknowledgement

This project was completed as part of a Deep Learning Practical Examination to gain hands-on experience with neural networks, computer vision, sequence modeling, and transformer-based NLP.

If you find this project useful, consider giving it a ⭐ on GitHub!

---

<p align="center">
  **Thank You for Visiting!** 💙
</p>
