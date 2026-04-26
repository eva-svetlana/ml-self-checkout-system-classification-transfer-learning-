# Grocery Image Classification system for Smart Self-Checkout
# ml-self-checkout-system-classification-transfer-learning
This project develops a grocery image classification system for smart self-checkout. Using the Freiburg dataset with a 70/20/10 split, EfficientNetB0 with transfer learning was fine-tuned for accurate and efficient predictions, forming a strong foundation for automated retail solutions.


## Overview
This project focuses on building an image classification system for grocery products as a step toward a smart self-checkout solution. The goal is to automatically recognize items from images and support more accurate and efficient retail processes.

## Approach
The system is based on deep learning and transfer learning. Instead of training a model from scratch, a pre-trained EfficientNetB0 model (ImageNet) was fine-tuned for this specific task. This approach improves performance while reducing training time and computational cost.

## Model Architecture
- Base Model: EfficientNetB0 (pre-trained on ImageNet)
- Transfer Learning: Fine-tuning on custom dataset
- Custom Layers: Fully connected classification layers added on top
- Framework: TensorFlow / Keras

## Dataset
- **Freiburg Groceries Dataset**
- Contains images of common grocery items (e.g., chips, juice, spices, chocolate)
- Organized into class-based folders
- Data split:
  - Training: 70%
  - Validation: 20%
  - Testing: 10%

## Features
- Image preprocessing and normalization  
- Automated dataset loading using directory structure  
- Model training and validation  
- Performance evaluation using accuracy and loss  
- Prediction on new images  

## How to Run
1. Open the notebook in Google Colab  
2. Install required libraries
3. Chnage runtime to T4-GPU
4. Run all cells step by step  
5. Train the model and evaluate results  

## Results
The model achieves strong classification performance on the dataset and demonstrates the effectiveness of transfer learning for image recognition tasks.

## Future Improvements
- Add object detection (e.g., YOLO / Faster R-CNN)  
- Real-time video processing  
- Integration with checkout and billing systems  

## Author
**Svetlana Alkhasova**  
Bachelor of Information Technology (Computer Science & AI)  
Murdoch University Dubai
