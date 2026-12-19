# hack-o-week-17-18
# Deep Learning & Generative AI with PyTorch

### Exploring Neural Networks, Computer Vision, Sequence Modeling, Transfer Learning, and NLP

## Overview

This repository contains hands-on implementations of fundamental and advanced concepts in **Deep Learning and Generative Artificial Intelligence (GenAI)** using Python, PyTorch, Torchvision, and Hugging Face Transformers.

The notebook explores neural network development, model training, optimization, computer vision, sequential data processing, transfer learning, and Large Language Model (LLM) inference.

The objective is to develop practical understanding of modern AI workflows through implementation and experimentation in Google Colab.

## Technologies & Tools

- **Programming Language:** Python
- **Deep Learning Framework:** PyTorch
- **Computer Vision:** Torchvision, CNN, MobileNetV2
- **Natural Language Processing:** Hugging Face Transformers
- **AI Models:** DistilBERT, Qwen2.5-1.5B-Instruct
- **Libraries:** NumPy, Datasets, Accelerate
- **Environment:** Google Colab / Jupyter Notebook

## Key Implementations

### 1. PyTorch Fundamentals & Automatic Differentiation
- Tensor operations and gradient tracking.
- Understanding PyTorch Autograd.
- Implementing a basic linear model.
- Mean Squared Error (MSE) loss calculation.
- Weight and bias optimization using Gradient Descent.

### 2. Convolutional Neural Networks (CNN)
- Building a custom CNN architecture.
- Convolution and pooling operations.
- Batch Normalization and ReLU activation.
- Dropout regularization.
- Training and validation workflows.
- Early Stopping to control overfitting.

### 3. Recurrent Neural Networks (LSTM)
- Working with sequential datasets.
- Understanding LSTM architecture.
- Processing time-series and sequential inputs.
- Extracting hidden-state representations.
- Implementing an LSTM-based classification model.

### 4. Transfer Learning with MobileNetV2
- Loading pretrained MobileNetV2 weights.
- Freezing pretrained feature extraction layers.
- Modifying the classification head.
- Adapting pretrained architectures for custom classification tasks.

### 5. Natural Language Processing (NLP)
- Implementing sentiment analysis using DistilBERT.
- Working with pretrained transformer pipelines.
- Performing text classification.

### 6. Generative AI & Large Language Models
- Loading Qwen2.5-1.5B-Instruct using Hugging Face.
- Running local model inference in Google Colab.
- Context-based question answering.
- Prompt-based text generation.
- Exploring conversational message formats.

## Project Structure

```text
Deep-Learning-Generative-AI/
│
├── Deep_Learning_GenAI.ipynb
└── README.md
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

### 2. Navigate to the Project

```bash
cd YOUR-REPOSITORY
```

### 3. Install Dependencies

```bash
pip install torch torchvision numpy transformers datasets accelerate
```

### 4. Run the Notebook

Open the notebook using either:

- Google Colab
- Jupyter Notebook
- JupyterLab

For the pretrained transformer models, an internet connection is required for downloading model weights. A GPU-enabled runtime is recommended for faster inference.

## Learning Outcomes

Through these implementations, this repository demonstrates practical exposure to:

- Deep Learning fundamentals and neural network training.
- Automatic differentiation and gradient-based optimization.
- CNN and LSTM architectures.
- Model regularization and validation techniques.
- Transfer Learning and pretrained models.
- Transformer-based NLP applications.
- Large Language Model inference and prompt engineering.
- Practical experimentation with modern AI frameworks.

## Future Enhancements

- Implement custom datasets for real-world classification.
- Compare CNN architectures and optimization techniques.
- Fine-tune pretrained transformer models.
- Explore additional open-source LLM architectures.
- Develop interactive AI applications using trained models.

## Author

**Janhavi Admane**

AI & Machine Learning Student | Aspiring AI/ML Engineer

Interested in Artificial Intelligence, Machine Learning, Deep Learning, Generative AI, and Full-Stack Development.

---

*This repository is part of my continuous learning journey in Artificial Intelligence and Machine Learning.*
