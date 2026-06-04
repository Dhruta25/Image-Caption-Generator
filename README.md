# 🖼️ Image Caption Generator using Deep Learning (CNN + RNN/LSTM)

## 📌 Overview

This project is an AI-powered Image Captioning System that automatically generates natural language descriptions for images. The model combines the power of Convolutional Neural Networks (CNNs) for visual feature extraction and Recurrent Neural Networks (RNNs) with Long Short-Term Memory (LSTM) units for sequence generation.

Given an input image, the system analyzes the visual content and generates a meaningful caption describing the objects, actions, and scene present in the image.

---

## 🚀 Problem Statement

Computers can recognize objects in images, but understanding an entire scene and describing it in human language is a much more challenging task.

The goal of this project is to bridge the gap between Computer Vision and Natural Language Processing by developing an Image Captioning model that can:

- Understand image content
- Identify important visual features
- Generate grammatically correct captions
- Produce human-readable descriptions

---

## 🧠 Deep Learning Architecture

The model follows an Encoder-Decoder architecture.

### 1. CNN Encoder (Feature Extraction)

A pre-trained DenseNet201 Convolutional Neural Network is used as a feature extractor.

Instead of performing image classification, the final classification layer is removed, and the CNN extracts high-level visual features from the image.

Input Image → DenseNet201 → Feature Vector

The extracted feature vector captures important information such as:

- Objects present in the image
- Shapes and textures
- Spatial relationships
- Scene context

---

### 2. Text Processing

The captions from the Flickr8K dataset are cleaned and tokenized.

Steps performed:

- Text preprocessing
- Vocabulary creation
- Word indexing using Tokenizer
- Sequence generation
- Padding sequences to fixed length

Example:

Caption:

"A dog jumps to catch a frisbee"

Converted to:

[1, 45, 78, 16, 103, 9, 55]

---

### 3. RNN + LSTM Decoder

The extracted image features are combined with the processed text sequences and passed to an LSTM-based decoder.

The LSTM learns:

- Sentence structure
- Word dependencies
- Contextual relationships
- Caption generation patterns

Unlike traditional RNNs, LSTMs can remember long-term dependencies and overcome the vanishing gradient problem.

Image Features + Previous Words → LSTM → Next Word Prediction

The model predicts one word at a time until the complete caption is generated.

---

## 🔄 Working Pipeline

1. User uploads an image.
2. Image is preprocessed and resized.
3. DenseNet201 extracts visual features.
4. Features are passed to the trained decoder.
5. LSTM predicts the next word sequentially.
6. Words are generated one-by-one until the END token is reached.
7. Final caption is displayed to the user.

Flow:

Image
↓
DenseNet201 (CNN Encoder)
↓
Feature Vector
↓
RNN / LSTM Decoder
↓
Word-by-Word Generation
↓
Final Caption

---

## 📂 Dataset

### Flickr8K Dataset

The model is trained on the Flickr8K dataset containing:

- 8,000 images
- 5 captions per image
- Diverse real-world scenes

The dataset helps the model learn relationships between visual content and natural language descriptions.

---

## 🛠️ Technologies Used

### Deep Learning

- TensorFlow
- Keras
- CNN
- RNN
- LSTM

### Computer Vision

- DenseNet201
- Image Feature Extraction

### NLP

- Tokenization
- Sequence Modeling
- Word Embeddings

### Deployment

- Streamlit
- GitHub

---

## 📈 Model Components

| Component | Purpose |
|------------|----------|
| DenseNet201 | Image Feature Extraction |
| Tokenizer | Text-to-Sequence Conversion |
| Embedding Layer | Word Representation |
| LSTM | Caption Generation |
| Dense Layer | Next Word Prediction |

---

## 📁 Project Structure

Image-Captioning-App/

├── main.py

├── model.keras

├── feature_extractor.keras

├── tokenizer.pkl

├── requirements.txt

├── README.md

└── .gitignore

---

## 🎯 Sample Predictions

Input Image:

Dog catching a frisbee

Generated Caption:

"A black and white dog jumps to catch a frisbee."

---

Input Image:

Child eating food

Generated Caption:

"A young boy is eating a sandwich."

---

Input Image:

Mountain landscape

Generated Caption:

"A group of hikers resting near a mountain."

---

## 💡 Key Learnings

Through this project, I gained hands-on experience in:

- Deep Learning Architectures
- Computer Vision
- Natural Language Processing
- CNN Feature Extraction
- Sequence Modeling with LSTMs
- Encoder-Decoder Networks
- Streamlit Deployment
- End-to-End AI Application Development

---

## 🔮 Future Improvements

- Beam Search Decoding
- Attention Mechanism
- Transformer-Based Captioning
- BLIP Model Integration
- BLEU Score Evaluation
- Multi-language Caption Generation
- Cloud Deployment

---

## 👨‍💻 Author

Dhrutabrata Biswal

B.Tech Biotechnology, NIT Rourkela

AI/ML Enthusiast | Deep Learning | Computer Vision | NLP

GitHub: https://github.com/your-github-username

LinkedIn: https://linkedin.com/in/your-linkedin