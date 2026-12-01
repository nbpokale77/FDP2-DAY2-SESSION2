# ANN for Handwritten Digit Recognition using MNIST

A hands-on practical notebook demonstrating an Artificial Neural Network (ANN) for recognizing handwritten digits (0–9) using the MNIST dataset and TensorFlow/Keras.

## Overview

MNIST contains grayscale images of handwritten digits. Each image is 28 × 28 pixels. This notebook loads the dataset, normalizes image pixel values, builds a feed-forward neural network, trains it, and evaluates it on test data.

## Learning Objectives

- Explain the input, hidden, and output layers of an ANN.
- Load and normalize the MNIST handwritten digit dataset.
- Build a feed-forward neural network using Keras.
- Train and evaluate the model and interpret the observed performance.

## Model Architecture

- **Input:** 28 × 28 grayscale image
- **Flatten:** Converts the image to a 784-value vector
- **Dense hidden layer:** 128 neurons, ReLU activation
- **Dropout:** 0.2 dropout rate
- **Output layer:** 10 neurons, Softmax activation for digit classes 0–9
- **Optimizer:** Adam
- **Loss:** Sparse categorical cross-entropy
- **Training:** 5 epochs, batch size 128 (as configured in the notebook)

## Dataset

The notebook loads MNIST through `keras.datasets.mnist`. The dataset is automatically downloaded by Keras when needed. Image pixel values are converted to `float32` and normalized from the 0–255 range to the 0–1 range.

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn (listed in the practical environment)
- Google Colab or Jupyter Notebook

## How to Run

### Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload or open `01_ANN_MNIST.ipynb` from this repository.
3. Run the notebook cells in order.
4. Review the training output, evaluation metrics, and visualizations.

### Local Jupyter environment

1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
   cd YOUR-REPOSITORY
   ```
2. Install dependencies (or install the notebook's listed packages):
   ```bash
   pip install tensorflow numpy pandas matplotlib scikit-learn
   ```
3. Start Jupyter and open the notebook:
   ```bash
   jupyter notebook
   ```

## Results

Run the notebook to obtain the actual training history, test loss, test accuracy, and any visualizations. Do not report example or assumed metrics as measured results; record the values produced by your runtime.

## Repository Structure

```text
.
├── index.html
├── README.md
└── 01_ANN_MNIST.ipynb
```

## GitHub Pages (Optional)

The `index.html` file provides a static project landing page. To publish it with GitHub Pages:

1. Push `index.html` and the notebook to the repository's root.
2. Open **Settings → Pages** in GitHub.
3. Select **Deploy from a branch**.
4. Choose the `main` branch and `/ (root)` folder, then save.

GitHub Pages hosts the static landing page only; it does not execute the TensorFlow notebook. Run the notebook in Colab or Jupyter to train and evaluate the model.

## Viva-Voce Questions

1. What is an artificial neuron?
2. Why is a Flatten layer used for MNIST?
3. Why are image pixel values normalized?
4. What is the role of Softmax in the output layer?
5. What is the difference between training and testing data?

## Conclusion

This practical illustrates a basic ANN workflow for handwritten digit classification: data loading and normalization, neural network construction, training, and evaluation. Further experiments can compare architectures, activation functions, optimizers, dropout rates, and training settings.
