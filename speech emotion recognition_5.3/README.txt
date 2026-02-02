Assignment 5.3 - Fully Connected Neural Network (FCNN) Approach

Project: Speech Emotion Recognition

1. Project Overview
This project implements a Fully Connected Neural Network (FCNN) to classify emotions from the TESS (Toronto Emotional Speech Set) dataset. 
The model is designed to predict emotion classes using audio features extracted from speech signals.

2. Dataset
- Dataset Name: TESS (Toronto Emotional Speech Set)
- Source: Publicly available dataset
- Number of samples: 2800+ audio files
- Number of classes: 7 emotions (angry, disgust, fear, happy, neutral, pleasant surprise, sad)
- Data type: Audio (.wav)

3. Files Included
- code.ipynb :       Collab Notebook containing preprocessing, feature extraction, FCNN training, evaluation, and plots.
- report.docx :      Word document report with methodology, results, and discussion.
- README.txt :      This file, describing project and submission details.
- features.csv :      Preprocessed/extracted features saved for ML/DL models.

4. Setup & Installation
Required Python libraries:
- numpy
- pandas
- librosa
- matplotlib
- seaborn
- scikit-learn
- tensorflow
- python-docx (if generating report programmatically)

To install missing libraries:
pip install numpy pandas librosa matplotlib seaborn scikit-learn tensorflow python-docx

5. How to Run
1. Ensure the TESS dataset is uploaded and extracted. Update `DATASET_PATH` in the notebook.
2. Open `code.ipynb` in Jupyter Notebook or Google Colab.
3. Run all cells sequentially:
   - Data loading & preprocessing
   - Feature extraction
   - FCNN model construction and training
   - Evaluation & visualization
   - Analysis and discussion
4. Results include accuracy, F1-score, confusion matrix, and training/validation curves.

6. Notes
t.- Training may take a few minutes depending on system hardware.
- Model parameters (hidden layers, neurons, epochs) can be adjusted in the notebook.
- Comparison with classical ML (Assignment 5.2) is included in the notebook and report.

7. Author
- Tahreem Azam
- Zainab Shahzad