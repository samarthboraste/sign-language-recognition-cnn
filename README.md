# Sign Language Recognition using CNN

A deep learning project that classifies static American Sign Language (ASL) hand gestures into alphabet categories using a Convolutional Neural Network (CNN).

## 📌 Project Overview

This project uses the Sign Language MNIST dataset to recognize 24 static hand-sign classes representing letters of the English alphabet (excluding J and Z, which require motion).

The objective is to build and evaluate a CNN model capable of classifying grayscale hand-sign images.

## Dataset

- **Dataset:** Sign Language MNIST
- **Training samples:** 27,455
- **Testing samples:** 7,172
- **Image dimensions:** 28 × 28 pixels
- **Image format:** Grayscale
- **Number of classes:** 24

The dataset contains pixel values and corresponding alphabet labels.

## Methodology

1. Loaded and explored the training and testing datasets.
2. Separated image features and target labels.
3. Encoded the target labels.
4. Reshaped images into 28 × 28 grayscale format.
5. Normalized pixel values to the range 0–1.
6. Split the training data into training and validation sets.
7. Applied image augmentation to the training data.
8. Built and trained a Convolutional Neural Network.
9. Evaluated the model on the separate test dataset.

## Model Architecture

The CNN consists of:

- Convolutional layers with 75, 50 and 25 filters.
- Max pooling.
- Flatten layer.
- Fully connected Dense layer with 512 neurons.
- Dropout regularization.
- Softmax output layer with 24 classes.

## 📊 Model Performance

| Metric | Result |
|---|---:|
| Training Accuracy | 98.53% |
| Validation Accuracy | 99.95% |
| Test Accuracy | 99.82% |
| Test Loss | 0.0073 |
| Correct Predictions | 7,159 |
| Incorrect Predictions | 13 |

## Results and Visualizations

### Training vs Validation Accuracy

![Training Accuracy](results/training_accuracy.png)

### Training vs Validation Loss

![Training Loss](results/training_loss.png)

### Confusion Matrix

![Confusion Matrix](results/confusion_matrix.png)

### Sample Predictions

![Sample Predictions](results/sample_predictions.png)

## Project Structure

```text
sign-language-recognition-cnn/
├── notebooks/
│   └── Sign_Language_Recognition_CNN.ipynb
├── models/
│   └── sign_language_model.keras
├── results/
│   ├── training_accuracy.png
│   ├── training_loss.png
│   ├── confusion_matrix.png
│   └── sample_predictions.png
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation and Usage

Clone the repository:

```bash
git clone https://github.com/samarthboraste/sign-language-recognition-cnn.git
cd sign-language-recognition-cnn
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook notebooks/Sign_Language_Recognition_CNN.ipynb
```

## Saved Model

The trained model is available at:

`models/sign_language_model.keras`

It can be loaded using TensorFlow/Keras:

```python
from tensorflow.keras.models import load_model

model = load_model("models/sign_language_model.keras")
```

## Limitations

- The project classifies static hand-sign images.
- Letters J and Z are excluded because they require motion.
- It does not perform real-time sign language translation.

## 🛠️ Technologies Used

Python · TensorFlow · Keras · NumPy · Pandas · Matplotlib · Seaborn · Scikit-learn

## Author

**Samarth Boraste**

GitHub: [@samarthboraste](https://github.com/samarthboraste)