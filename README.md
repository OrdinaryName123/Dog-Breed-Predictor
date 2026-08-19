# 🐕 Dog Breed Classification AI

### An End-to-End Computer Vision & Deep Learning Project

**83.11% Top-1 Accuracy** · **97.92% Top-5 Accuracy** · **17,155 Test Images**

A computer vision project exploring the use of **transfer learning and deep learning** to automatically classify dogs by breed from images.

The final model uses a pretrained **EfficientNet-B3** architecture, fine-tuned on a large-scale dog-breed dataset using **PyTorch**.

---

## 📸 Example Predictions

The trained model was used to classify individual dog images and return its highest-probability breed predictions.

### Example 1

![Dog Breed Prediction](screenshots/prediction_1.png)

### Example 2

![Dog Breed Prediction](screenshots/prediction_2.png)

### Example 3

![Dog Breed Prediction](screenshots/prediction_3.png)

> **Note:** Replace the image filenames above with the screenshots you actually add to the `screenshots` folder.

---

# 📌 Project Overview

Dog breed classification is a challenging computer vision problem due to the visual similarities between many different breeds.

This project investigates how effectively a deep-learning model can distinguish between a large number of dog breeds from images.

The project covers the machine-learning workflow from **dataset preparation through to model evaluation and model export**.

### The project includes:

- 📊 Large-scale dataset preparation
- 🖼️ Image preprocessing
- 🔄 Data augmentation
- 🧠 Transfer learning
- ⚙️ Model fine-tuning
- ⚖️ Class imbalance handling
- 🧪 Training experimentation
- 📈 Model evaluation
- 🐕 Per-breed performance analysis
- 💾 TorchScript model export

> **Important:** The neural-network architecture itself was not designed from scratch. The project uses the established **EfficientNet-B3 architecture** with pretrained weights. The main focus of the project was applying, training, evaluating and integrating the model within a complete machine-learning pipeline.

---

# 🧠 Model & Approach

The final model is based on **EfficientNet-B3**.

Rather than training the network entirely from random initialisation, the project uses **transfer learning**. A model pretrained on ImageNet was used as the starting point and then fine-tuned for dog-breed classification.

The original classification layer was replaced with a classifier corresponding to the number of dog breeds in the dataset.

### Model Configuration

| Component | Configuration |
|---|---|
| **Architecture** | EfficientNet-B3 |
| **Approach** | Transfer Learning / Fine-Tuning |
| **Framework** | PyTorch |
| **Pretrained Weights** | ImageNet |
| **Input Size** | 224 × 224 |
| **Input Channels** | RGB |
| **Optimiser** | AdamW |
| **Learning Rate Scheduler** | OneCycleLR |
| **Loss Function** | Weighted Cross-Entropy |
| **Label Smoothing** | 0.1 |
| **Mixup** | α = 0.4 |
| **Training Epochs** | 20 |
| **Batch Size** | 32 |

---

# 📊 Dataset

The project uses a large-scale collection of dog images sourced from online datasets.

The dataset contains **hundreds of thousands of images** covering a large number of dog breeds.

Images were organised into separate:

- **Training**
- **Validation**
- **Test**

sets.

The final test set contained **17,155 images** that were not used during model training.

The complete image dataset is **not included in this repository** due to its size and the licensing/redistribution conditions associated with third-party images.

---

# 🖼️ Image Preprocessing

Images were processed into a consistent format before being passed to the model.

## Training Augmentation

The training pipeline included:

- Random resized cropping
- Random horizontal flipping
- Colour jitter
- Random rotation
- Tensor conversion
- ImageNet normalisation

These augmentations were used to expose the model to variations in image composition, lighting, orientation and appearance.

## Validation & Test Preprocessing

Validation and test images used a deterministic preprocessing pipeline:

- Resize to 256 × 256
- Centre crop to 224 × 224
- Tensor conversion
- ImageNet normalisation

Using a consistent test preprocessing pipeline helps make the final evaluation reproducible.

---

# ⚙️ Training

The model was trained using **PyTorch** and **timm**.

Several techniques were incorporated into the training process to improve generalisation and handle the characteristics of the dataset.

## 🔀 Mixup

**Mixup augmentation** was used during training to create additional variation by combining pairs of training images and their corresponding labels.

## ⚖️ Class-Weighted Loss

The dataset contains different numbers of examples for different breeds.

To reduce the influence of class imbalance, class weights were calculated and incorporated into the cross-entropy loss function.

## 🎯 Label Smoothing

Label smoothing was used with a value of **0.1** to reduce overconfidence in predictions and improve generalisation.

## 📈 OneCycle Learning Rate

A **OneCycleLR** learning-rate schedule was used to dynamically adjust the learning rate throughout training.

---

# 🏆 Final Results

The final model was evaluated on **17,155 held-out test images**.

| Metric | Result |
|---|---:|
| **Test Images** | **17,155** |
| **Correct Predictions** | **14,257** |
| **Incorrect Predictions** | **2,898** |
| **Top-1 Accuracy** | **83.11%** |
| **Top-5 Accuracy** | **97.92%** |

### What does this mean?

**Top-1 accuracy of 83.11%**

The correct breed was the model's highest-probability prediction for **83.11% of test images**.

**Top-5 accuracy of 97.92%**

The correct breed appeared within the model's five highest-probability predictions for **97.92% of test images**.

This demonstrates that while the model does not always select the correct breed as its first prediction, it is generally able to identify a small group of likely breeds containing the correct answer.

---

# 📈 Per-Breed Performance

Overall accuracy does not tell the complete story.

Performance varied considerably between individual breeds. Some breeds achieved accuracy above **95%**, while visually similar or more difficult breeds produced substantially lower results.

### Examples of High-Performing Breeds

| Breed | Accuracy |
|---|---:|
| Afghan Hound | **99.36%** |
| Pembroke | **99.22%** |
| Keeshond | **98.35%** |
| Saint Bernard | **98.31%** |
| Scottish Deerhound | **97.62%** |
| German Short-Haired Pointer | **96.58%** |
| Pug | **95.00%** |

### Examples of More Challenging Breeds

| Breed | Accuracy |
|---|---:|
| Walker Hound | **20.39%** |
| Appenzeller | **47.83%** |
| Cardigan | **51.55%** |
| Papillon | **52.40%** |
| Yorkshire Terrier | **55.19%** |
| Shih Tzu | **55.28%** |
| Samoyed | **56.27%** |

These results demonstrate that some breeds are considerably more difficult to distinguish than others, particularly when breeds have similar physical characteristics.

---

# 🧪 Development & Experimentation

The project involved iterative experimentation with different training configurations and approaches.

The objective was not simply to train a model once, but to investigate how different changes to the training pipeline affected classification performance.

Areas explored included:

- Model architecture selection
- Transfer learning
- Training epochs
- Learning-rate configuration
- Data augmentation
- Class weighting
- Mixup augmentation
- Label smoothing
- Optimisation strategies
- Model evaluation

The final EfficientNet-B3 configuration was selected based on its validation performance before being evaluated against the held-out test set.

---

# 💾 Model Export

After training, the PyTorch model was exported to **TorchScript**.

TorchScript allows the trained model to be serialised so that it can be loaded and executed outside of the original training environment.

The exported model provides a foundation for future deployment and integration into other applications or platforms.

---

# ⚠️ Limitations

Despite achieving strong overall performance, the model does not classify every breed equally well.

The per-breed results demonstrate significant differences between classes.

Performance can be affected by factors such as:

- Image quality
- Lighting
- Dog pose
- Backgrounds
- Occlusion
- Similar-looking breeds
- Limited examples of certain breeds

The model should therefore be considered a **dog-breed classification system rather than a definitive identification tool**.

---

# 🛠️ Technologies

### Programming & Machine Learning

- **Python**
- **PyTorch**
- **torchvision**
- **timm**
- **TensorFlow**
- **NumPy**
- **scikit-learn**
- **Pillow**

### Concepts

- **Deep Learning**
- **Computer Vision**
- **Transfer Learning**
- **Image Classification**
- **Data Augmentation**
- **Model Fine-Tuning**
- **GPU-Accelerated Training**
- **Model Evaluation**
- **TorchScript**

---

# 📁 Repository Structure

```text
dog-breed-classifier/
│
├── training/
│   └── Training and experimentation code
│
├── evaluation/
│   └── Evaluation and testing code
│
├── data/
│   └── Dataset preparation / processing code
│
├── models/
│   └── Trained model / TorchScript export
│
├── screenshots/
│   ├── prediction_1.png
│   ├── prediction_2.png
│   └── prediction_3.png
│
├── requirements.txt
└── README.md
```

## 📚 What I Learned

This project provided practical experience across the machine-learning development lifecycle, including:

- Large-scale dataset preparation
- Image preprocessing
- Computer vision
- Deep learning
- Transfer learning
- PyTorch
- TensorFlow
- Data augmentation
- Handling class imbalance
- Model fine-tuning
- Training optimisation
- Model evaluation
- Per-class performance analysis
- GPU-accelerated training
- TorchScript model export
- Debugging and iterative experimentation

Most importantly, the project provided practical experience taking a machine-learning problem from a large<img width="603" height="177" alt="prediction_1" src="https://github.com/user-attachments/assets/7278e918-3b26-4622-8536-dbbaa80db693" />
 raw dataset through to a trained, evaluated and exportable model.

## 👨‍💻 Author

**Morgan John**

BSc Computer Science  
Cardiff University

GitHub: [OrdinaryName123](https://github.com/OrdinaryName123)
