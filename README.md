# SCT_ML_4: Hand Gesture Recognition

CNN model that classifies 10 hand gestures from images.
SkillCraft Technology ML Internship, Task 04.

## Dataset
[LeapGestRecog](https://www.kaggle.com/datasets/gti-upm/leapgestrecog) (Kaggle)

## Approach
- Grayscale images resized to 64x64
- Person-wise split: subjects 0-6 train, 7 validation, 8-9 test
- CNN with 3 convolution layers, dropout and data augmentation
- Early stopping on validation loss

## Result
Test accuracy: 0.8285%

## Tools
Python, TensorFlow/Keras, NumPy, Matplotlib, scikit-learn
