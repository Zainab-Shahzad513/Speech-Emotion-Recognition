Assignment 5.4 – Recurrent Neural Network Based Classification

Course Project: Speech Emotion Recognition

------------------------------------------------------------
1. Project Overview
------------------------------------------------------------
This assignment implements Recurrent Neural Network (RNN) based deep learning
models for speech emotion recognition using time-series audio data.
The goal is to compare Simple RNN, LSTM, and GRU models for emotion classification
and analyze their performance.

------------------------------------------------------------
2. Dataset Information
------------------------------------------------------------
Dataset Name: Toronto Emotional Speech Set (TESS)

Source: Kaggle Dataset
https://www.kaggle.com/datasets/ejlok1/toronto-emotional-speech-set-tess

Description:
- Audio recordings of emotional speech
- File format: .wav
- Recorded using professional studio microphones
- Noise-free environment
- Number of emotions: 7
  (angry, disgust, fear, happy, neutral, pleasant surprise, sad)

------------------------------------------------------------
3. Files Included in Submission
------------------------------------------------------------
- code.ipynb
    Jupyter Notebook containing:
     - Data loading and preprocessing
     - Sequential feature preparation (MFCC time-series)
     - RNN, LSTM, and GRU model implementations
     - Model training and evaluation
     - Accuracy, F1-score, confusion matrix
     - Training vs validation loss curves
     - Comparison of recurrent models

- report.pdf
  Detailed report including:
    - Dataset description
    - Model architecture explanation
    - Performance comparison
    - Analysis and discussion
    - Comparison with FCNN (Assignment 5.3)
    - Limitations of recurrent models

- README.txt
  This file.

------------------------------------------------------------
4. Development Environment & Tools Used
------------------------------------------------------------
Development Environment:
- VS Code
- Jupyter Notebook extension

Programming Language:
- Python 3.x

Libraries Used:
- numpy
- pandas
- librosa
- matplotlib
- seaborn
- scikit-learn
- tensorflow / keras

------------------------------------------------------------
5. How to Run the Notebook
------------------------------------------------------------
1. Extract the TESS dataset and place it in the project directory.
2. Open code.ipynb in VS Code or Jupyter Notebook.
3. Update dataset path if required.
4. Run all cells sequentially from top to bottom.
5. Training and evaluation results will be displayed inside the notebook.

------------------------------------------------------------
6. Models Implemented
------------------------------------------------------------
- Simple Recurrent Neural Network (RNN)
- Long Short-Term Memory (LSTM)
- Gated Recurrent Unit (GRU)

------------------------------------------------------------
7. Evaluation Metrices
------------------------------------------------------------
- Accuracy
- F1-score
- Confusion Matrix
- Training vs Validation Loss Curves

------------------------------------------------------------
8. Key Observations
------------------------------------------------------------
- LSTM and GRU performed better than Simple RNN.
- Recurrent models outperform Fully Connected Neural Networks
  by preserving temporal information.
- Performance depends on dataset size and training configuration.

------------------------------------------------------------
9. Authors
------------------------------------------------------------
- Tahreem Azam (BSEF23M539)
- Zainab Shahzad (BSEF23M513)