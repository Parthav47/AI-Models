🧠 U-Net–Based Semantic Segmentation for Urban Scene Understanding

📖 Overview

This project focuses on semantic segmentation of urban scenes using a custom-built U-Net deep learning architecture.
The goal is to accurately classify each pixel of an image into one of several semantic categories — enabling precise scene understanding for applications
like autonomous driving, urban analytics, and infrastructure planning.

The model achieves competitive accuracy using both Intersection over Union (IoU) and Dice Coefficient as evaluation metrics, ensuring robust performance 
on complex street-level datasets.

🎯 Objective

To design and train a lightweight, high-performing U-Net model capable of segmenting multi-class urban scenes with high spatial accuracy and efficient computation.

🧩 Key Features

🏗 Custom U-Net Architecture built from scratch using TensorFlow/Keras

📈 Performance Metrics: IoU and Dice Coefficient integrated during training

⚡ Enhanced Generalization through early stopping and adaptive learning

🧠 Efficient Learning: Achieved ~0.77 accuracy, ~0.72 Dice score, and ~0.56 IoU

💾 Model Persistence: Auto-saves best model (best_model.keras) and training history for reusability

📊 Visualization Suite: Parallel plots of loss, accuracy, IoU, and Dice metrics for real-time insights

🧠 Model Architecture Summary
Layer Type	Output Shape	Parameters	Description
Conv2D + ReLU	(128,256,32)	896	Initial feature extraction
MaxPooling2D	(64,128,32)	0	Downsampling
Conv2D (x2)	(32,64,128)	221,440	Deep feature encoding
UpSampling + Concatenate	(128,256,96)	0	Decoder reconstruction
Output Layer	(128,256,5)	165	Softmax for class segmentation

Total Parameters: 471,685 (≈1.8 MB model size)

🧪 Training Summary
Metric	Training	Validation
Accuracy	0.77	0.75
Dice Coefficient	0.72	0.71
IoU	0.56	0.56
Loss	0.78	0.79

Optimizer: Adam (1e-4)
Loss Function: Categorical Crossentropy
Batch Size: 8
Epochs: 50 (early stopping applied)

💾 Model Saving & Reuse

The model automatically saves checkpoints and training history:

best_model.keras → Best performing model  
history.pkl → Training metrics (loss, accuracy, IoU, Dice)


To reuse:

from tensorflow.keras.models import load_model
import pickle

best_model = load_model("best_model.keras",
                        custom_objects={'iou_coef': iou_coef, 'dice_coef': dice_coef})

with open("history.pkl", "rb") as f:
    history = pickle.load(f)

🧰 Technologies Used

Python 3.10+

TensorFlow / Keras – Model building and training

NumPy, Matplotlib, Pickle – Data handling and visualization

Google Colab – Training environment with GPU acceleration

📊 Results Visualization

Visualizations generated after each training session:

Training vs Validation Loss

Training vs Validation Accuracy

Training vs Validation IoU

Training vs Validation Dice

Visual comparison between input image, ground truth mask, and predicted mask

🧱 Dataset

Urban street-level scene dataset provided by CEAM Computer Vision Challenge.

Preprocessed into NumPy arrays:

challenge_images.npy – RGB image data

challenge_masks.npy – Corresponding segmentation masks

🚀 Future Scope

Integrate ResNet-based encoder (U-Net++) for deeper feature learning

Deploy as an interactive segmentation web app

Add real-time inference using ONNX or TensorRT optimization

👨‍💻 Developer

Parthav Udayasankar
Computer Vision & AI Enthusiast 
