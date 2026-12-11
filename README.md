# Deep Learning Lab

A collection of Jupyter notebooks from the Deep Learning Lab. Each lab is organized, covering the progression from individual neurons and forward propagation to backpropagation, hyperparameter tuning, regularization, weight initialization, and convolutional neural networks. Core algorithms are implemented both from scratch with NumPy and with TensorFlow/Keras.

## Labs

| Folder | Topics | Notebooks |
| --- | --- | --- |
| `2_Neurons_and_Perceptrons` | Single neuron model, activation functions, multi-input perceptrons, decision boundaries | 2.1 – 2.5 |
| `3_Forward_Propagation` | Layer-wise forward passes, ReLU, softmax classification, weather probability model | 3.0 – 3.4 |
| `4_Backpropagation` | Gradient derivation, backpropagation from scratch, TensorFlow and Keras implementations | 4.0 – 4.4 |
| `5_Hyperparameter_Tuning` | Optimizer comparison, Keras Tuner search, learning rate, epochs, batch size | 5.1 – 5.4 |
| `6_Regularization_and_Optimization` | Vanishing gradients, early stopping, class imbalance, regularization | 6.1 – 6.3 |
| `9_Weight_Initialization` | Zero, random, Xavier (Glorot), and He initialization | 9.1 – 9.4 |
| `10_CNN_Fundamentals` | Strides, padding, pooling, manual pooling with NumPy, max-pooling gradients | 10.1 – 10.6 |

Lab numbers follow the course schedule; folders are included for the sessions covered in this repository.

## Repository Structure

```text
.
├── Dataset/                       # Shared datasets for all labs
│   ├── diabetes_prediction_dataset.csv
│   ├── passengers.csv
│   ├── weather_data.csv
│   └── weather_dataset.csv
├── 2_Neurons_and_Perceptrons/
│   ├── 2.1_Single_Neuron_Model.ipynb
│   ├── ...
│   └── scripts/                  # Standalone Python implementations
├── 3_Forward_Propagation/
│   ├── 3.0_Forward_Propagation_Demo.ipynb
│   └── ...
├── 4_Backpropagation/
│   ├── 4.0_Backpropagation_Notes.ipynb
│   └── ...
├── 5_Hyperparameter_Tuning/
├── 6_Regularization_and_Optimization/
├── 9_Weight_Initialization/
├── 10_CNN_Fundamentals/
├── requirements.txt
└── README.md
```

Notebook names follow the pattern `Lab.Task_Title.ipynb`. Files numbered `x.0` are supplementary material or notes that precede the numbered tasks.

## Datasets

| Dataset | Used in | Description |
| --- | --- | --- |
| `weather_dataset.csv` | Lab 3 | Weather observations with temperature, humidity, wind, pressure, and rainfall |
| `weather_data.csv` | Lab 4 | Reduced weather features for classification experiments |
| `passengers.csv` | Lab 4 | Monthly passenger counts for regression experiments |
| `diabetes_prediction_dataset.csv` | Labs 5 and 6 | 100,000 patient records with demographic, clinical, and lifestyle features |

All datasets are stored in the root `Dataset/` folder. Notebooks reference them with paths relative to the repository root, so start Jupyter from the repository root before running any notebook.

## Getting Started

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
jupyter lab  # run from the repository root
```

## Tools

- Python 3
- NumPy and pandas for numerical work and data handling
- Matplotlib for visualization
- scikit-learn for preprocessing, splits, and metrics
- TensorFlow / Keras for model building and training
- Keras Tuner for hyperparameter search
