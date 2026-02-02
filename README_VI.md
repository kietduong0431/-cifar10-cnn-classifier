# CIFAR-10 CNN Image Classification
# 
## Mô hình Convolutional Neural Network để phân loại ảnh từ dataset CIFAR-10 sử dụng TensorFlow và Keras

## 📊 Tổng quan Project

Project này triển khai một CNN để phân loại ảnh màu từ dataset CIFAR-10. Model sử dụng các kỹ thuật deep learning hiện đại:
- **Batch Normalization**: Để training nhanh và ổn định hơn
- **Dropout**: Để tránh overfitting
- **Learning Rate Scheduling**: Giảm learning rate thích ứng
- **He Normal Initialization**: Tối ưu cho hàm activation ReLU

## 🎯 Kết quả

| Metric | Giá trị |
|--------|---------|
| Training Accuracy | ~93% |
| Validation Accuracy | ~87% |
| Test Accuracy | ~87.5% |
| Final Loss | ~0.40 |

## 🚀 Bắt đầu

### Yêu cầu

```bash
pip install -r requirements.txt
```

### Chạy Model

```bash
python cnn_classifier.py
```

Hoặc chạy Jupyter Notebook:
```bash
jupyter notebook cnn_(2).ipynb
```

Điều này sẽ:
1. Load và tiền xử lý dataset CIFAR-10
2. Build và train model CNN
3. Hiển thị tiến trình training với điều chỉnh learning rate
4. Đánh giá model trên test data
5. Visualize training history
6. Lưu model đã train vào `my_best_cifar10_model.keras`

## 📁 Cấu trúc Project

```
project1/
├── README.md                 # Tài liệu project
├── cnn_(2).ipynb             # Jupyter Notebook với code
├── requirements.txt          # Các dependencies Python
├── .gitignore                # File bỏ qua của Git
├── .gitattributes            # Cấu hình Git
└── my_best_cifar10_model.keras  # Model đã lưu (sau khi train)
```

## 🏗️ Kiến trúc Model

Model CNN theo kiến trúc progressive:

```
Input Shape: (32, 32, 3) - Ảnh RGB CIFAR-10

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

## 📈 Chi tiết Training

- **Optimizer**: Adam
- **Loss Function**: Sparse Categorical Cross-Entropy
- **Epochs**: 10
- **Batch Size**: 32
- **Learning Rate**: Bắt đầu từ 0.001, giảm 50% nếu val_loss không cải thiện

## 🖼️ Thông tin Dataset

Dataset CIFAR-10 gồm 60,000 ảnh 32x32 màu trong 10 classes:

| Class ID | Category  |
|----------|-----------|
| 0        | Airplane  |
| 1        | Automobile |
| 2        | Bird      |
| 3        | Cat       |
| 4        | Deer      |
| 5        | Dog       |
| 6        | Frog      |
| 7        | Horse     |
| 8        | Ship      |
| 9        | Truck     |

- **Training Set**: 50,000 ảnh
- **Test Set**: 10,000 ảnh

## 📊 Tiến trình Training mẫu

| Epoch | Train Acc | Val Acc  | Val Loss | Learning Rate |
|-------|-----------|----------|----------|---------------|
| 1     | 45.7%     | 66.9%    | 0.9641   | 0.0010        |
| 2     | 70.8%     | 72.8%    | 0.7647   | 0.0010        |
| 4     | 81.3%     | 81.7%    | 0.5347   | 0.0010        |
| 7     | 89.9%     | 85.9%    | 0.4232   | 0.0005        |
| 10    | ~93%      | ~87%     | ~0.40    | 0.00025       |

## 🔧 Tùy chỉnh

```python
# Điều chỉnh kiến trúc model trong create_cifar10_model()
# Thay đổi số epochs
history = model.fit(..., epochs=20)
# Điều chỉnh learning rate
model.compile(optimizer=tf.keras.optimizers.Adam(learning_rate=0.0001), ...)
```

## 📝 License

Project này được cấp phép theo Apache License 2.0.

## 🙏 Acknowledgments

- Dựa trên [TensorFlow CIFAR-10 CNN Tutorial](https://www.tensorflow.org/tutorials/images/cnn)
- Dataset CIFAR-10 bởi [Alex Krizhevsky](https://www.cs.toronto.edu/~kriz/cifar.html)
