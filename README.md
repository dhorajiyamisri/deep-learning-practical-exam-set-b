# 🧠 Deep Learning Practical Exam – Set B

<p align="center">
  <img src="assets/deep-learning-banner.png" alt="Deep Learning Practical Exam Banner" width="100%">
</p>

* * *

## 📄 Problem Statement

The objective of this practical examination is to implement and understand different Deep Learning techniques through hands-on experiments.

This project covers Artificial Neural Networks (ANN), image processing using OpenCV, Convolutional Neural Networks (CNN), Recurrent Neural Networks (RNN/LSTM), and Transformer-based Natural Language Processing (NLP).

The work includes data preprocessing, model building, training, evaluation, visualization, and performance comparison.

* * *

## 📂 Project Files

📄 File | 📌 Description
--- | ---
📓 `DeepLearning_Practical_Exam_SetB.ipynb` | Main notebook containing all practical tasks
🖼️ `data/opencv_images/` | Images used for OpenCV operations
📊 `outputs/plots/` | Training graphs and evaluation visualizations
🧠 `outputs/models/` | Saved ANN, CNN and LSTM models
🖼️ `outputs/opencv/` | Processed images and OpenCV outputs
📈 `outputs/model_comparison.csv` | Model performance comparison
📘 `summary_report.md` | Overall project report
📦 `requirements.txt` | Python dependencies
🖼️ `assets/` | README banner and project visuals

* * *

## 🛠 Tools Used

- Python
- TensorFlow & Keras
- Scikit-learn
- OpenCV
- Hugging Face Transformers
- NumPy & Pandas
- Matplotlib & Seaborn
- Jupyter Notebook

* * *

## 🎬 Project Demo

The project demonstrates five major Deep Learning implementations and a final model comparison.

*Add actual project output screenshots here.*

* * *

## 🧬 Step 1: Artificial Neural Network (ANN) – Breast Cancer Classification

### 1.1 Load & Understand Dataset

    from sklearn.datasets import load_breast_cancer

    cancer = load_breast_cancer(as_frame=True)
    df = cancer.frame

    print(df.shape)

> 🎯 Insight: The dataset contains 569 samples and 30 input features, along with the target column.

### 1.2 Data Preprocessing

    X = df.drop(columns=['target'])
    y = df['target']

    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.2, random_state=42, stratify=y
    )

> 🎯 Insight: Stratified splitting maintains the class distribution in training and testing data.

### 1.3 Feature Scaling

    scaler = StandardScaler()

    X_train = scaler.fit_transform(X_train)
    X_test = scaler.transform(X_test)

> 🎯 Insight: StandardScaler brings features to a comparable scale and helps neural networks train effectively.

### 1.4 ANN Model Architecture

    model = Sequential([
        Input(shape=(30,)),
        Dense(32, activation='relu'),
        Dropout(0.3),
        Dense(16, activation='relu'),
        Dense(1, activation='sigmoid')
    ])

> 🎯 Insight: ReLU learns patterns in hidden layers, while Sigmoid produces a binary classification output.

### 1.5 Model Evaluation

| Metric | Result |
|---|---:|
| Test Accuracy | 96.49% |
| True Negative | 41 |
| False Positive | 1 |
| False Negative | 3 |
| True Positive | 69 |

> 🎯 Insight: The ANN achieved 96.49% test accuracy on the breast cancer test dataset.

* * *

## 🔧 Step 2: Computer Vision using OpenCV

### 2.1 Load Images

    image = cv2.imread(image_path)
    rgb_image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

> 🎯 Insight: OpenCV loads images in BGR format, while RGB is commonly used for displaying images with Matplotlib.

### 2.2 Resize & Grayscale Conversion

    resized = cv2.resize(image, (200, 200))
    gray = cv2.cvtColor(resized, cv2.COLOR_BGR2GRAY)

> 🎯 Insight: Resizing standardizes image dimensions, and grayscale conversion simplifies image processing.

### 2.3 Noise Removal & Thresholding

    blurred = cv2.medianBlur(gray, 5)

    _, threshold = cv2.threshold(
        blurred, 0, 255,
        cv2.THRESH_BINARY + cv2.THRESH_OTSU
    )

> 🎯 Insight: Median Blur reduces noise, while Otsu Thresholding automatically selects a threshold value.

### 2.4 Contour Detection

    contours, hierarchy = cv2.findContours(
        threshold,
        cv2.RETR_EXTERNAL,
        cv2.CHAIN_APPROX_SIMPLE
    )

> 🎯 Insight: Contours help identify object boundaries in processed images.

### 2.5 Image Transformation

    flipped = cv2.flip(image, 1)

    rotated = cv2.warpAffine(
        image, rotation_matrix, (width, height)
    )

> 🎯 Insight: Image flipping and rotation are useful image transformation operations.

### 2.6 Generated Visualizations

- Original Images
- Contour Detection
- Apple Color Histogram
- Image Flip and Rotation
- Final 5 × 5 Processing Grid

> 🎯 Insight: OpenCV provides multiple techniques to analyze, transform, and process images.

* * *

## 📐 Step 3: Convolutional Neural Network (CNN) – Fashion MNIST

### 3.1 Load Dataset

    from tensorflow.keras.datasets import fashion_mnist

    (X_train, y_train), (X_test, y_test) = fashion_mnist.load_data()

> 🎯 Insight: Fashion MNIST contains 10 categories of clothing and footwear images.

### 3.2 Data Preprocessing

    X_train = X_train / 255.0
    X_test = X_test / 255.0

    X_train = X_train.reshape(-1, 28, 28, 1)
    X_test = X_test.reshape(-1, 28, 28, 1)

> 🎯 Insight: Normalization scales pixel values between 0 and 1. Reshaping prepares images for CNN input.

### 3.3 CNN Architecture

    model = Sequential([
        Conv2D(32, (3,3), activation='relu',
               input_shape=(28,28,1)),
        MaxPooling2D((2,2)),
        Conv2D(64, (3,3), activation='relu'),
        MaxPooling2D((2,2)),
        Flatten(),
        Dense(128, activation='relu'),
        Dropout(0.3),
        Dense(10, activation='softmax')
    ])

> 🎯 Insight: Convolution layers extract image features, while pooling reduces spatial dimensions.

### 3.4 Model Training

    history = model.fit(
        X_train, y_train,
        epochs=8,
        batch_size=64,
        validation_split=0.2
    )

> 🎯 Insight: The model learns patterns from fashion images over multiple training epochs.

### 3.5 Model Evaluation

| Metric | Result |
|---|---:|
| Training Images | 20,000 |
| Testing Images | 4,000 |
| Test Accuracy | 88.40% |
| Epochs | 8 |
| Batch Size | 64 |

> 🎯 Insight: CNN achieved 88.40% test accuracy on the selected Fashion MNIST test samples.

* * *

## 🔵 Step 4: RNN / LSTM – IMDB Sentiment Analysis

### 4.1 Load Dataset

    from tensorflow.keras.datasets import imdb

    (X_train, y_train), (X_test, y_test) = imdb.load_data(
        num_words=10000
    )

> 🎯 Insight: IMDB contains movie reviews represented as sequences of integer word IDs.

### 4.2 Sequence Padding

    X_train = pad_sequences(X_train, maxlen=100)
    X_test = pad_sequences(X_test, maxlen=100)

> 🎯 Insight: Padding makes all review sequences the same length so they can be processed in batches.

### 4.3 LSTM Model Architecture

    model = Sequential([
        Embedding(10000, 32),
        LSTM(32),
        Dense(1, activation='sigmoid')
    ])

> 🎯 Insight: The Embedding layer converts word IDs into vectors, and LSTM learns information from the sequence.

### 4.4 Model Training

    model.compile(
        optimizer='adam',
        loss='binary_crossentropy',
        metrics=['accuracy']
    )

    history = model.fit(
        X_train, y_train,
        epochs=5,
        batch_size=64
    )

> 🎯 Insight: Binary cross-entropy is used because the task predicts positive or negative sentiment.

### 4.5 Model Evaluation

| Metric | Result |
|---|---:|
| Training Samples | 10,000 |
| Testing Samples | 5,000 |
| Vocabulary Size | 10,000 |
| Maximum Sequence Length | 100 |
| Test Accuracy | 79.96% |

> 🎯 Insight: LSTM learns sequential information from movie reviews to predict sentiment.

* * *

## 🤖 Step 5: Transformer-Based NLP

### 5.1 Tokenization

    from transformers import AutoTokenizer

    tokenizer = AutoTokenizer.from_pretrained(
        "distilbert-base-uncased"
    )

    tokens = tokenizer(
        "This product is amazing!",
        return_tensors="pt"
    )

> 🎯 Insight: Tokenization converts text into tokens and numerical representations that transformer models can understand.

### 5.2 Sentiment Analysis

    sentiment_model = pipeline(
        "sentiment-analysis",
        model="cardiffnlp/twitter-roberta-base-sentiment-latest"
    )

    result = sentiment_model(
        "The product quality is excellent!"
    )

> 🎯 Insight: The transformer predicts sentiment using contextual information from the input text.

### 5.3 Named Entity Recognition (NER)

    ner_model = pipeline(
        "ner",
        model="dslim/bert-base-NER",
        aggregation_strategy="simple"
    )

    entities = ner_model(
        "Google was founded by Larry Page and Sergey Brin."
    )

> 🎯 Insight: NER identifies important entities such as people, organizations, and locations.

### 5.4 Custom E-commerce Review Analysis

The project tests 20 custom e-commerce reviews using a transformer sentiment model.

- Positive Reviews
- Negative Reviews
- Neutral Reviews
- Confidence Score Analysis

> 🎯 Insight: Transformer models can analyze customer opinions and identify sentiment in natural language.

### 5.5 Transformer Model Summary

| Task | Model |
|---|---|
| Tokenization | DistilBERT Tokenizer |
| Sentiment Analysis | Twitter-RoBERTa |
| Named Entity Recognition | BERT Base NER |

* * *

## 📈 Step 6: Model Comparison & Overall Analysis

### 6.1 Model Performance Comparison

| Model | Dataset | Test Accuracy |
|---|---|---:|
| ANN | Breast Cancer | 96.49% |
| CNN | Fashion MNIST | 88.40% |
| LSTM | IMDB Reviews | 79.96% |
| Transformer | Custom Reviews | 100% on 16 positive/negative samples |

*Transformer accuracy is based on the evaluated positive/negative subset of the custom review sample. It is not directly comparable with the ANN, CNN, and LSTM test accuracies.*

> 🎯 Insight: Different Deep Learning architectures are designed for different types of data. ANN handles tabular data, CNN handles images, LSTM handles sequences, and Transformers handle contextual language tasks.

### 6.2 Overall Learning Outcomes

- Implemented ANN classification.
- Performed image processing using OpenCV.
- Built a CNN for image classification.
- Implemented LSTM for sentiment analysis.
- Explored Transformer-based NLP.
- Evaluated and compared model performance.

* * *

## 📂 Project Workflow

    Dataset Loading       → Data collection and exploration
    Preprocessing         → Cleaning, scaling and transformation
    ANN                   → Breast Cancer Classification
    OpenCV                → Image Processing and Contours
    CNN                   → Fashion MNIST Classification
    LSTM                  → IMDB Sentiment Analysis
    Transformers          → Sentiment Analysis and NER
    Comparison            → Model Evaluation and Analysis
    Final Report          → Summary and Learning Outcomes

* * *

## ⚙️ Installation & Setup

    pip install -r requirements.txt

    jupyter notebook DeepLearning_Practical_Exam_SetB.ipynb

📌 Open the notebook and execute the cells in the correct order.

* * *

## ✅ Next Steps

- Improve model performance through hyperparameter tuning.
- Experiment with additional CNN architectures.
- Compare RNN, GRU, and LSTM models.
- Fine-tune transformer models on larger datasets.
- Develop an interactive Deep Learning application.

* * *

## 🙏 Thank You

Thank you for exploring this Deep Learning Practical Exam project!

If you found this project useful, consider giving the repository a ⭐ Star.
