# Epileptic Seizure Recognition using Deep Learning & Keras Tuner

A deep learning classification project that analyzes multi-channel EEG brainwave signal recordings to distinguish epileptic seizure activity from non-seizure states.

## Overview
Detecting epileptic seizures accurately from electroencephalogram (EEG) data is essential for timely medical diagnosis and monitoring. This project builds and tunes a deep neural network on time-series EEG numerical features to classify seizure vs. non-seizure recordings.

## Tech Stack
- **Language:** Python
- **Deep Learning & Tuning:** TensorFlow, Keras, Keras Tuner
- **Data Processing & Visualization:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
- **Environment:** Google Colab

## Workflow
1. **Data Preprocessing:** Cleaned multi-channel EEG signal data, converted labels for binary seizure classification, and standardized numerical features using `StandardScaler`.
2. **Model Architecture:** Built a Deep Neural Network (DNN) with Dense and Dropout layers for tabular time-series classification.
3. **Hyperparameter Tuning:** Used **Keras Tuner** to automatically optimize the number of hidden units, dropout rates, and learning rate to maximize validation accuracy and reduce overfitting.
4. **Evaluation:** Evaluated model performance on unseen test data using accuracy, precision, recall, and confusion matrix metrics.

## How to Run
1. Click the **Open in Colab** badge at the top of the notebook.
2. Run all cells sequentially to preprocess the EEG dataset, run Keras Tuner optimization, and view evaluation results.

## Author
**Priya Italiya**  
- GitHub: [github.com/italiyapriya](https://github.com/italiyapriya)  
- LinkedIn: [linkedin.com/in/priya-italiya-969249406](https://www.linkedin.com/in/priya-italiya-969249406)
