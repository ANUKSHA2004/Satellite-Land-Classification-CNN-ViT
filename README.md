
# Satellite Land Classification using CNN & Vision Transformer

## Project Overview

This project explores deep learning techniques for satellite image classification using Convolutional Neural Networks (CNNs), Vision Transformers (ViTs), and hybrid CNN-ViT architectures.

The objective is to classify agricultural land from satellite imagery by leveraging spatial feature extraction, self-attention mechanisms, and transfer learning.

This project is based on the IBM AI Capstone Project with Deep Learning.

## Project Objectives

- Preprocess and prepare satellite image datasets.
- Develop CNN models using TensorFlow/Keras and PyTorch.
- Implement Vision Transformer architectures.
- Apply transfer learning and fine-tuning techniques.
- Explore hybrid CNN-ViT architectures.
- Compare and evaluate deep learning models.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Python | Programming |
| TensorFlow | Deep learning |
| Keras | Model development |
| PyTorch | Deep learning implementation |
| NumPy | Numerical computation |
| Pandas | Data handling |
| Matplotlib | Data visualization |
| Scikit-learn | Model evaluation |
| Jupyter Notebook | Experimentation |

## Project Architecture

```mermaid
flowchart TD
    A[Satellite Image Dataset] --> B[Data Preprocessing]
    B --> C[Data Augmentation]
    C --> D[CNN Model]
    C --> E[Vision Transformer]
    D --> F[Hybrid CNN-ViT Model]
    E --> F
    D --> G[Model Evaluation]
    E --> G
    F --> G
    G --> H[Performance Comparison]
    H --> I[Land Classification]
```

## Model Architectures

### 1. Convolutional Neural Network (CNN)

CNNs extract spatial features such as edges, textures, shapes, and patterns from satellite images.

Key concepts:

- Convolutional layers
- Pooling layers
- Activation functions
- Feature extraction
- Fully connected layers
- Image classification

### 2. Vision Transformer (ViT)

Vision Transformers process images as sequences of patches and use self-attention mechanisms to capture relationships between different image regions.

Key concepts:

- Image patch embeddings
- Positional encoding
- Multi-head self-attention
- Transformer encoder
- Classification head

### 3. Hybrid CNN-ViT Architecture

The hybrid architecture combines CNN-based local feature extraction with Transformer-based global context modeling.

Potential advantages:

- Effective spatial feature extraction
- Global contextual understanding
- Improved feature representation
- Complementary learning capabilities

## Transfer Learning

Transfer learning enables the reuse of knowledge learned by pretrained models for domain-specific image classification.

The project explores:

- Pretrained model initialization
- Feature extraction
- Layer freezing
- Fine-tuning
- Domain-specific adaptation

## Model Evaluation

The following metrics can be used to evaluate classification performance:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- ROC-AUC
- Training and Validation Loss

## Experimental Results

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---|---|---|---|
| CNN - Keras | TBD | TBD | TBD | TBD |
| CNN - PyTorch | TBD | TBD | TBD | TBD |
| Vision Transformer | TBD | TBD | TBD | TBD |
| Hybrid CNN-ViT | TBD | TBD | TBD | TBD |

Actual experimental results will be added after validating the completed notebooks.

## Real-World Applications

- Agricultural land monitoring
- Precision farming
- Satellite image analysis
- Environmental monitoring
- Land-use classification
- Remote sensing
- Geospatial intelligence
- Smart agriculture

## Skills Demonstrated

- Artificial Intelligence
- Deep Learning
- Computer Vision
- Convolutional Neural Networks
- Vision Transformers
- Self-Attention Mechanisms
- Transfer Learning
- Fine-Tuning
- Data Preprocessing
- Model Training and Evaluation
- Hybrid Neural Network Architectures

## Future Enhancements

- Experiment with advanced pretrained vision models.
- Perform hyperparameter optimization.
- Implement explainable AI using Grad-CAM.
- Compare model inference speed and computational cost.
- Develop a Streamlit-based prediction dashboard.
- Deploy the model using FastAPI and Docker.
- Explore multimodal AI for satellite image interpretation.

## Author

**Anuksha K**

- M.Tech Data Science
- B.Tech Artificial Intelligence and Data Science
- Interested in Generative AI, LLMs, Agentic AI, and Deep Learning.
