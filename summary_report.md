# Deep Learning Practical Exam – Set B
### Practical Project Summary Report

## 1. Project Overview

This project was completed as part of the Deep Learning Practical Examination – Set B. The main objective was to implement and understand five important Deep Learning concepts using Python, TensorFlow, Keras, OpenCV, and Hugging Face Transformers.

The project covers Artificial Neural Networks (ANN), image preprocessing using OpenCV, Convolutional Neural Networks (CNN), Recurrent Neural Networks (RNN/LSTM), and Transformer-based models.

## 2. Tasks and Datasets Used

### Task 1: Artificial Neural Network (ANN)

The Breast Cancer Wisconsin Diagnostic dataset was used, containing 569 patient records and 30 numerical features. An ANN model was developed using Dense layers, ReLU, Sigmoid activation, and Dropout. The model achieved **96.49% accuracy**. This task helped me understand binary classification and overfitting prevention.

### Task 2: OpenCV Image Processing

Five images containing different objects were used to demonstrate image preprocessing. Operations included resizing, grayscale conversion, median blur, Otsu thresholding, contour detection, and colour histogram extraction. Image augmentation was also performed using horizontal flipping and rotation. This task demonstrated how images can be prepared before feeding them into a CNN.

### Task 3: Convolutional Neural Network (CNN)

The Fashion-MNIST dataset was used with 20,000 training images and 4,000 testing images. A CNN architecture was developed using Conv2D, MaxPooling2D, Flatten, Dense, and Dropout layers. The model achieved **88.40% test accuracy**. Training curves and a confusion matrix were used to evaluate classification performance.

### Task 4: Recurrent Neural Network (RNN/LSTM)

The IMDB Movie Reviews dataset was used with 10,000 training reviews and 5,000 testing reviews. Text sequences were padded to a fixed length and processed using an Embedding layer and LSTM network. The model achieved **79.96% test accuracy**. This task helped me understand sequential data processing and sentiment classification.

### Task 5: Transformers

Pre-trained Hugging Face Transformer pipelines were used for sentiment analysis and Named Entity Recognition (NER). Twenty custom e-commerce product reviews were analysed, along with five sentences for NER. The model correctly classified all 16 clearly positive and negative reviews in the reported evaluation. Tokenization, confidence scores, and entity extraction were also explored.

## 3. Key Learnings

During this project, I learned how different Deep Learning architectures solve different problems. ANN works well with structured data, CNN extracts spatial features from images, and LSTM processes sequential text data. Transformers use self-attention to understand relationships between words. I also learned the importance of data preprocessing, model evaluation, visualization, and saving trained models.

## 4. Challenges Faced

The most challenging parts were understanding the architecture of different neural networks, preparing datasets, handling image preprocessing operations, and interpreting model evaluation results. Debugging errors and managing Python libraries also improved my practical programming skills.

## 5. Future Improvements

In the future, I would like to improve model performance through hyperparameter tuning, experiment with advanced CNN and LSTM architectures, and fine-tune Transformer models using Indian English and Hinglish product reviews. I would also explore deploying these models as real-world applications.

## 6. Conclusion

Overall, this practical examination provided valuable hands-on experience with five important Deep Learning concepts. It improved my understanding of neural networks, computer vision, natural language processing, and model evaluation. This project has strengthened my foundation for developing more advanced AI and Deep Learning applications.