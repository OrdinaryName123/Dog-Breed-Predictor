🐕 Dog Breed Classification AI

An end-to-end computer vision and deep learning project for automated dog breed classification.

The project explores how transfer learning can be used to classify dogs across a large number of breeds. A pretrained EfficientNet-B3 model was fine-tuned using a large-scale dataset of dog images, with additional techniques including data augmentation, Mixup, class-weighted loss and label smoothing.

The final model achieved 83.11% Top-1 accuracy and 97.92% Top-5 accuracy on a held-out test set of 17,155 images.

Note: The neural network architecture itself is based on the established EfficientNet-B3 architecture rather than being designed from scratch. The project focuses on the complete machine-learning pipeline, including dataset preparation, preprocessing, training, experimentation, evaluation and model export.

📌 Project Overview

Dog breed classification is a challenging computer vision problem due to the visual similarities between many breeds.

This project was developed to investigate how effectively a deep-learning model could distinguish between a large number of dog breeds from images.

The project covers the machine-learning workflow from dataset preparation through to final model evaluation:

Large-scale image dataset preparation
Image preprocessing
Data augmentation
Transfer learning
Model fine-tuning
Class imbalance handling
Training experimentation
Model evaluation
Per-breed performance analysis
TorchScript model export

The final model was trained to classify dogs across the full set of breeds represented in the dataset.

🧠 Model & Approach

The final model uses EfficientNet-B3 as its underlying architecture.

Rather than training an entire neural network from random initialisation, the project uses transfer learning, starting from a model pretrained on ImageNet and adapting it to the dog-breed classification task.

The original classification layer was replaced with a new classifier corresponding to the number of dog breeds in the dataset.

Model configuration
Component	Configuration
Architecture	EfficientNet-B3
Approach	Transfer Learning / Fine-Tuning
Framework	PyTorch
Pretrained weights	ImageNet
Input size	224 × 224
Input channels	RGB
Optimiser	AdamW
Learning-rate scheduler	OneCycleLR
Loss function	Weighted Cross-Entropy
Label smoothing	0.1
Mixup	α = 0.4
Training epochs	20
Batch size	32
📊 Dataset

The project uses a large-scale collection of dog images sourced from online datasets.

The dataset contains hundreds of thousands of images covering a large number of dog breeds.

Images were organised into separate training, validation and test sets to allow the final model to be evaluated against images that were not used during training.

The complete image dataset is not included in this repository due to its size and the licensing/redistribution conditions associated with third-party images.

The repository contains the relevant code used for dataset processing and preparation.

🖼️ Image Preprocessing

Images were processed into a consistent format before being passed to the model.

Training augmentation

The training pipeline included:

Random resized cropping
Random horizontal flipping
Colour jitter
Random rotation
Tensor conversion
ImageNet normalisation

These augmentations were used to expose the model to variations in image composition, lighting, orientation and appearance.

Validation & test preprocessing

Validation and test images used a deterministic preprocessing pipeline:

Resize to 256 × 256
Centre crop to 224 × 224
Tensor conversion
ImageNet normalisation

Using a consistent test preprocessing pipeline ensures that the final evaluation is reproducible.

⚙️ Training

The model was trained using PyTorch and timm.

Several techniques were incorporated into the training process to improve generalisation and handle the characteristics of the dataset.

Mixup

Mixup augmentation was used during training to create additional variation by combining pairs of training images and their corresponding labels.

Class-weighted loss

The dataset contains different numbers of examples for different breeds.

To reduce the influence of class imbalance, class weights were calculated and incorporated into the cross-entropy loss function.

Label smoothing

Label smoothing was used with a value of 0.1 to reduce overconfidence in predictions and improve generalisation.

OneCycle learning-rate scheduling

A OneCycle learning-rate schedule was used to dynamically adjust the learning rate throughout training.

🏆 Results

The final model was evaluated on 17,155 held-out test images.

Metric	Result
Test images	17,155
Correct predictions	14,257
Incorrect predictions	2,898
Top-1 Accuracy	83.11%
Top-5 Accuracy	97.92%

The Top-5 result indicates that in 97.92% of test images, the correct breed appeared within the model's five highest-probability predictions.

The model therefore performed substantially better when multiple candidate breeds were considered rather than requiring the correct breed to be the single highest-probability prediction.

📈 Per-Breed Performance

Performance varied considerably between individual breeds.

Some breeds achieved accuracy above 95%, while visually similar or more difficult breeds produced substantially lower results.

For example:

Breed	Accuracy
Afghan Hound	99.36%
Pembroke	99.22%
Saint Bernard	98.31%
Keeshond	98.35%
Scottish Deerhound	97.62%
German Short-Haired Pointer	96.58%
Pug	95.00%
Bloodhound	94.96%
Collie	90.29%
Golden Retriever	78.54%
Samoyed	56.27%
Papillon	52.40%
Cardigan	51.55%
Walker Hound	20.39%

This demonstrates that overall accuracy does not tell the complete story. Some breeds are considerably more difficult to distinguish than others, particularly when breeds have similar physical characteristics.

🖼️ Example Predictions

📍 PUT YOUR SCREENSHOTS HERE

This is where I would put your screenshots of the model making predictions.

For example:

Top 3 Predicted Breeds:


1. Golden Retriever (94.21%)
2. Labrador Retriever (3.81%)
3. Chesapeake Bay Retriever (0.72%)

You could have 3–5 examples.

Example 1

Example 2

Example 3

Example 4

I'd recommend choosing screenshots that show different breeds and confidence levels, rather than four nearly identical examples.

If you have a screenshot of a prediction where the model got the breed correct with high confidence, definitely include that.

You could also include one interesting example where the correct breed wasn't #1 but appeared in the Top-5. That visually demonstrates why the 97.92% Top-5 accuracy is useful.

💾 Model Export

After training, the PyTorch model was exported to TorchScript.

TorchScript provides a way of serialising the trained model so that it can be loaded and executed outside of the original Python training environment.

The exported model can therefore be used as a basis for future deployment and integration into other applications or platforms.

🔬 Development & Experimentation

The project involved iterative experimentation with different training configurations and approaches.

The objective was not simply to train a model once, but to investigate how changes to the training pipeline affected classification performance.

Areas explored included:

Model architecture selection
Transfer learning
Training epochs
Learning-rate configuration
Data augmentation
Class weighting
Mixup augmentation
Label smoothing
Optimisation strategies
Model evaluation

The final EfficientNet-B3 configuration was selected based on its performance on the validation data before being evaluated against the held-out test set.

⚠️ Limitations

Despite achieving strong overall performance, the model does not classify every breed equally well.

The per-breed results demonstrate significant differences in performance between classes.

Breeds with similar physical characteristics can be particularly difficult to distinguish, and performance can also be affected by factors such as:

Image quality
Lighting
Dog pose
Backgrounds
Occlusion
Similar-looking breeds
Limited examples of certain breeds

The model should therefore be considered a dog-breed classification system rather than a definitive identification tool.

🛠️ Technologies
Python
PyTorch
torchvision
timm
TensorFlow
NumPy
scikit-learn
Pillow
CUDA
Computer Vision
Deep Learning
Transfer Learning
Git / GitHub
📁 Repository Structure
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
│   ├── prediction_3.png
│   └── prediction_4.png
│
├── requirements.txt
└── README.md

The full image dataset is not included because of its size and the licensing/redistribution conditions associated with the source images.

📚 What I Learned

This project provided practical experience across the machine-learning development lifecycle, including:

Large-scale dataset preparation
Image preprocessing
Computer vision
Deep learning
Transfer learning
PyTorch
TensorFlow
Data augmentation
Handling class imbalance
Model fine-tuning
Training optimisation
Model evaluation
Per-class performance analysis
TorchScript model export
Working with GPU-accelerated training
Debugging and iterative experimentation

Most importantly, the project gave me practical experience with the process of taking a machine-learning problem from a large raw dataset through to a trained, evaluated and exportable model.

👨‍💻 Author

Morgan John

BSc Computer Science
Cardiff University

GitHub: OrdinaryName123
