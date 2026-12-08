# Eye Disease Classification with CNN


  This project aims to classify eye diseases with a CNN (Convolutional Neural Network) using the MRL Eye Dataset.

  ## About the Project

  I developed a binary classification model that sorts the eye images in the MRL Eye Dataset into two classes: "awake" and "sleepy". I worked with a total of 84,898 images.

  **Dataset Split:**
  - Train: 50,937 images
  - Validation: 16,980 images
  - Test: 16,981 images


  ## Methods Used
  - **CNN Architecture**: I built a Convolutional Neural Network from scratch
  - **Data Augmentation**: I used rotation, zoom and horizontal flip
  - **Hyperparameter Optimization**: I tested 7 different configurations
  - **Grad-CAM**: I visualized which regions the model focuses on


  ## Results

  I ran into some technical problems during training, and the training could not be completed. However, I reached 94.94% validation accuracy in the first epoch. On the test set, I was able to classify with 53.15% accuracy.

  **Key Findings:**
  - The model predicts the "awake" class more often
  - The "sleepy" class has high precision (0.95) but low recall (0.05)
  - There is a class imbalance problem
  - The model actually predicts "awake" almost every time (recall: 1.00).

  Why this may have happened:
  1. **Class imbalance**: The "awake" class may be larger in the dataset
  2. **Insufficient training**: I could only train for 1 epoch
  3. **Threshold problem**: A 0.5 threshold may not be optimal


  - The model's performance must improve before it can be used in real life

  ## Technical Details

  ### Hyperparameter Optimization
  I tested 7 different configurations:
  - Baseline model
  - More filters (64, 128, 256)
  - High dropout (0.5)
  - L2 regularization (0.001)
  - Large dense layer (256)
  - Low learning rate (0.0001)
  - RMSprop optimizer


  **Detailed Metrics:**
  - Test Accuracy: 53.15%
  - Precision (Awake): 0.52
  - Recall (Awake): 1.00
  - F1-Score (Awake): 0.68
  - Precision (Sleepy): 0.95
  - Recall (Sleepy): 0.05
  - F1-Score (Sleepy): 0.10




- **Framework**: TensorFlow/Keras
- **Model Size**: ~49.36 MB
- **Batch Size**: 32
- **Epochs**: 25 (with early stopping)
- **Loss Function**: Binary Crossentropy
- **Callbacks**: EarlyStopping, ModelCheckpoint


## Conclusion and Future Work

In this project, I learned the fundamentals of CNNs, gained experience with hyperparameter optimization, and applied model interpretation techniques.

**Future Improvements:**
- Try transfer learning (VGG16, ResNet, EfficientNet)
- More advanced data augmentation (Mixup, CutMix)
- SMOTE or class weighting for class imbalance
- Improve performance with ensemble methods
- More reliable evaluation with cross-validation

**My Career Goals:**
- Specializing in psychology and cognitive science
- Human behavior analysis and AI integration
- Neuropsychology and brain-computer interfaces

**Future Potential of This Project:**
- **Automotive sector**: Driver fatigue detection and safety systems
- **Healthcare**: Detection of sleep disorders and neurological conditions
- **Psychology research**: Analysis of attention, fatigue and cognitive load


**Technical Improvements:**
- Improving model performance with transfer learning
- Optimization for real-time video analysis
- A user-friendly demo with a web interface

## Kaggle Notebook
https://www.kaggle.com/code/elifia/mrl-eye-dataset-cnn?scriptVersionId=264338901

MRL Eye Dataset: https://www.kaggle.com/code/kimkijun7/mrl-eye-dataset-tf-cnn-with-python
