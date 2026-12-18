 ECG Heartbeat Classification Using 1D CNN

Project Overview

This project uses a 1D Convolutional Neural Network (CNN) to classify ECG heartbeat signals into five categories using a dataset derived from the MIT-BIH Arrhythmia Database.

The goal is to explore how deep learning can identify patterns in biomedical signals.

This is an educational machine-learning project, not a medical device or diagnostic tool.

Objectives

- Load and explore ECG heartbeat data.
- Visualize different heartbeat categories.
- Preprocess ECG signals for deep learning.
- Build and train a 1D CNN model.
- Evaluate model performance using classification metrics.
- Visualize predictions and classification errors.

 Dataset

The dataset contains pre-segmented ECG heartbeat samples.

- 187 signal values per heartbeat.
- 1 label per heartbeat.
- Five heartbeat categories:

| Label | Category         |
|       |           
| N     | Normal           |
| S     | Supraventricular |
| V     | Ventricular      |
| F     | Fusion           |
| Q     | Unknown          |

The training dataset contains 87,554 samples, and the test dataset contains 21,892 samples.

 Model Architecture

A 1D CNN was developed using TensorFlow and Keras.

The architecture includes:

- Input layer: 187 × 1
- Three 1D convolutional layers
- Max pooling layers
- Flatten layer
- Dense layer with 64 neurons
- Dropout layer (0.3)
- Softmax output layer with five classes

The model was trained using:

- Optimizer: Adam
- Loss function: Sparse Categorical Crossentropy
- Evaluation metric: Accuracy
- Class weighting to address class imbalance
- Early stopping to help reduce overfitting

 Results

The final CNN v2 model achieved:

| Metric            | Result        |
|                   |               |
| Test accuracy     | 97.47%        |
| Test loss         | 0.0934        |
| Macro F1-score    | 0.87          |
| Weighted F1-score | 0.97          |

 Test Classification Report

| Class                | Precision | Recall | F1-score |
|                      |           |        |          |
| Normal (N)           | 0.99      | 0.99   | 0.99     |
| Supraventricular (S) | 0.80      | 0.73   | 0.76     |
| Ventricular (V)      | 0.91      | 0.94   | 0.92     |
| Fusion (F)           | 0.66      | 0.78   | 0.72     |
| Unknown (Q)          | 0.99      | 0.98   | 0.98     |

 Visualizations

The project includes:
- ECG heartbeat waveform comparisons.
- Heartbeat classification monitor.
- Five-class waveform comparison.
- Confusion matrix.
- Model prediction probabilities.

 Tools and Technologies

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras

Limitations

- The model was evaluated using a beat-level train/test split, not a patient-independent split.
- Performance on entirely unseen patients has not been established.
- Minority classes, particularly Supraventricular and Fusion, remain more challenging.
- Model confidence scores do not establish clinical certainty.
- The project is for educational purposes only and is not intended for medical diagnosis.

 Future Improvements

- Evaluate using patient-independent data splits.
- Investigate techniques for improving minority-class classification.
- Compare additional CNN architectures.
- Explore real-time ECG signal processing.
- Develop a graphical heartbeat visualization interface.

 Model File

The trained model is saved as:

`ECG_CNN_v2.keras`

Disclaimer

This project is an educational demonstration of biomedical signal processing and machine learning. It has not been clinically validated and must not be used to diagnose, monitor, or make medical decisions about patients.

 Author

Electrical Engineering Student  
Biomedical Signal Processing and Artificial Intelligence Project
