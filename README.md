# Epileptic Seizure Recognition using Deep Learning & Keras Tuner

A deep learning classification project that analyzes time-series electroencephalogram (EEG) brainwave recordings to detect epileptic seizure activity accurately and support clinical screening.

## Overview
Early and accurate identification of epileptic seizures from raw EEG signals helps neurologists reduce manual review time and improve patient monitoring. This project preprocesses 178-channel EEG time-series data, tunes hyperparameters using Keras Tuner, and trains a deep learning model to distinguish seizure activity from non-seizure brain states.

## Tech Stack
- **Language:** Python
- **Deep Learning & Tuning:** TensorFlow, Keras (1D-CNN / ANN), Keras Tuner
- **Data Analysis & Preprocessing:** Pandas, NumPy, Scikit-learn
- **Visualization:** Matplotlib, Seaborn
- **Environment:** Google Colab

## Workflow
1. **Exploratory Data Analysis (EDA):** Inspected class balance across EEG recording states, verified missing values, and visualized seizure vs. non-seizure waveform amplitudes.
2. **Data Preprocessing:** Converted multi-class labels into binary seizure vs. non-seizure targets, split data into training and testing sets, and standardized EEG signal features.
3. **Hyperparameter Tuning & Model Building:** Used Keras Tuner to optimize layer units, dropout rates, and learning rates for a 1D Convolutional Neural Network (1D-CNN) with ReLU and Sigmoid activations.
4. **Evaluation:** Assessed model performance using accuracy, precision, recall, F1-score, ROC-AUC, and confusion matrices.

## How to Run
1. Click the **Open in Colab** badge at the top of the notebook.
2. Upload `epileptic_seizure_data.csv` and execute all cells in order to preprocess the EEG signals, run hyperparameter tuning, and evaluate seizure predictions.

## Author
**Priya Italiya**  
- GitHub: [github.com/italiyapriya](https://github.com/italiyapriya)  
- LinkedIn: [linkedin.com/in/priya-italiya-969249406](https://www.linkedin.com/in/priya-italiya-969249406)
