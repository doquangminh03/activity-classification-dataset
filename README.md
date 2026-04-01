# Human Activity Classification Dataset

1 Description
This repository contains the dataset and code used for human activity classification based on accelerometer signals. The objective is to classify three activity states: Standing, Walking, and Running.

2 Dataset Contents
- Raw data files containing accelerometer signals for different activities
- Processed dataset used for training and testing
- Code for preprocessing, feature extraction, and classification

3 Features
Two features were extracted from each window:
- STD: standard deviation of the acceleration signal
- MAX: maximum value of the acceleration signal

4 Labels
- Standing
- Walking
- Running

5 Data Processing
The raw accelerometer data were sampled every 0.01 seconds. A window of 200 samples was used, corresponding to 2 seconds of data. For each window, STD and MAX were calculated and used as input features for classification.

6 Repository Structure
- `raw_data/` : raw accelerometer files
- `processed_data/` : processed dataset for model training/testing
- `code/` : source code for preprocessing and classification
7 Notes
This dataset was prepared for a human activity classification report and model evaluation using Random Forest (RF) and Support Vector Machine (SVM).
