# CIFAR-10 Image Classification with CNN

A Convolutional Neural Network (CNN) model for classifying images from the CIFAR-10 dataset using TensorFlow and Keras.

## 📊 Project Overview

This project implements a CNN for classifying color images from the CIFAR-10 dataset. The model uses modern deep learning techniques including:
- **Batch Normalization**: For faster and more stable training
- **Dropout**: To prevent overfitting
- **Learning Rate Scheduling**: Adaptive learning rate reduction
- **He Normal Initialization**: Optimized for ReLU activation functions

## 🎯 Results

| Metric | Value |
|--------|-------|
| Training Accuracy | ~93% |
| Validation Accuracy | ~87% |
| Test Accuracy | ~87.5% |
| Final Loss | ~0.40 |

## 🚀 Getting Started

### Prerequisites

```bash
pip install -r requirements.txt
```

### Running the Model

```bash
python cnn_classifier.py
```

This will:
1. Load and preprocess the CIFAR-10 dataset
2. Build and train the CNN model
3. Display training progress with learning rate adjustments
4. Evaluate the model on test data
5. Visualize training history
6. Save the trained model to `my_best_cifar10_model.keras`

## 📁 Project Structure

```
project1/
├── README.md                 # Project documentation
├── cnn_classifier.py         # Main CNN model implementation
├── requirements.txt          # Python dependencies
└── my_best_cifar10_model.keras  # Saved model (after training)
```

## 🏗️ Model Architecture

The CNN model follows a progressive architecture:

```
Input Shape: (32, 32, 3) - RGB CIFAR-10 images

Block 1: 64 filters
├── Conv2D(64) → BatchNorm → ReLU
├── Conv2D(64) → BatchNorm → ReLU
└── MaxPooling2D(2,2)

Block 2: 128 filters
├── Conv2D(128) → BatchNorm → ReLU
├── Conv2D(128) → BatchNorm → ReLU
└── MaxPooling2D(2,2) → Dropout(0.2)

Block 3: 256 filters
├── Conv2D(256) → BatchNorm → ReLU
├── Conv2D(256) → BatchNorm → ReLU
└── MaxPooling2D(2,2) → Dropout(0.3)

Classification Head
├── Flatten
├── Dense(512) → BatchNorm → ReLU → Dropout(0.4)
└── Dense(10) Output

Total Parameters: ~1.5M
```

## 📈 Training Details

- **Optimizer**: Adam
- **Loss Function**: Sparse Categorical Cross-Entropy
- **Epochs**: 10
- **Batch Size**: 32
- **Learning Rate**: Starts at 0.001, reduces by 50% if val_loss plateaus

## 🖼️ Dataset Information

The CIFAR-10 dataset consists of 60,000 32x32 color images in 10 classes:

| Class ID | Category   |
|----------|------------|
| 0        | Airplane   |
| 1        | Automobile |
| 2        | Bird       |
| 3        | Cat        |
| 4        | Deer       |
| 5        | Dog        |
| 6        | Frog       |
| 7        | Horse      |
| 8        | Ship       |
| 9        | Truck      |

- **Training Set**: 50,000 images
- **Test Set**: 10,000 images

## 📊 Sample Training Progress

| Epoch | Train Acc | Val Acc  | Val Loss | Learning Rate |
|-------|-----------|----------|----------|---------------|
| 1     | 45.7%     | 66.9%    | 0.9641   | 0.0010        |
| 2     | 70.8%     | 72.8%    | 0.7647   | 0.0010        |
| 4     | 81.3%     | 81.7%    | 0.5347   | 0.0010        |
| 7     | 89.9%     | 85.9%    | 0.4232   | 0.0005        |
| 10    | ~93%      | ~87%     | ~0.40    | 0.00025       |

## 🔧 Customization

```python
# Adjust model architecture in create_cifar10_model()
# Change number of epochs
history = model.fit(..., epochs=20)
# Adjust learning rate
model.compile(optimizer=tf.keras.optimizers.Adam(learning_rate=0.0001), ...)
```

## 📝 License

This project is licensed under the Apache License 2.0.

## 🙏 Acknowledgments

- Based on [TensorFlow CIFAR-10 CNN Tutorial](https://www.tensorflow.org/tutorials/images/cnn)
- CIFAR-10 dataset by [Alex Krizhevsky](https://www.cs.toronto.edu/~kriz/cifar.html)
