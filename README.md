Deep Learning for Traffic Sign Classification
Overview

This project implements a Convolutional Neural Network (CNN) to classify traffic signs into 43 categories using the [German Traffic Sign Recognition Benchmark (GTSRB)] dataset. The goal is to build a robust model that can support applications in autonomous driving and advanced driver assistance systems (ADAS) by accurately recognizing signs from image inputs.

Dataset

Over 50,000 labeled images across 43 traffic sign classes.

Images are 32×32 pixels, RGB format.

Dataset split: Train (34,799), Validation (4,410), Test (12,630)

Link to Download Dataset: https://www.dropbox.com/scl/fi/ibuax6kya537ofspf4a1k/traffic_signs_data.zip?rlkey=67mz7ku45mpqky178na4pxzix

Deep Learning for Traffic Sign

Preprocessing

Normalization using dataset-wide RGB mean & standard deviation.

Data augmentation: small rotations, translations, zoom, and brightness/contrast adjustments (no flips, to preserve semantics).

One-hot encoded labels and class weights to address imbalance.

Model Architecture

Deep CNN with Batch Normalization and Dropout.

Convolution + MaxPooling layers for hierarchical feature extraction.

Dense layers for classification into 43 classes.

Softmax output for probability distribution.

Results

Training Accuracy: ~99.8%

Validation Accuracy: 99.1% (Epoch 18, best checkpoint)

Macro and weighted F1-scores ≈ 0.99.

Confusion matrix and classification report confirm robust generalization across classes.

Sample predictions show strong performance, with minimal misclassifications in visually similar categories.

Visualizations

Training vs Validation Accuracy & Loss curves.

Confusion Matrix for validation set.

Classification Report with precision, recall, and F1-scores.
