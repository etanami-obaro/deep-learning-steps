Data Preparation
1. Data Collection

Gather sufficient data for your task (more data generally means better models)
Ensure data quality and relevance to your problem
Consider data diversity to prevent bias

2. Data Cleaning

Handle missing values
Remove duplicates and outliers
Fix inconsistencies and errors

3. Data Preprocessing
Normalization/Standardization

Scale features to similar ranges
Common methods: Min-Max scaling, Z-score normalization
Example: `print(x_normalized = (x - mean) / std)` 

Data Augmentation

Artificially expand your dataset
For images: rotation, flipping, cropping, color adjustments
For text: synonym replacement, back-translation
For audio: pitch shifting, time stretching

Encoding Categorical Variables

One-hot encoding for nominal categories
Label encoding for ordinal categories
Embeddings for high-cardinality features

4. Data Splitting

Training Set: 70-80% of data for learning
Validation Set: 10-15% for hyperparameter tuning and model selection
Test Set: 10-15% for final evaluation (never used during training)

Important: Ensure splits are representative and stratified when dealing with imbalanced classes.