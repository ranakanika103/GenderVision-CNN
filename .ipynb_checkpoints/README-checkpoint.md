# 🔍 GenderVision-CNN  
### Men–Women Classification using Deep Learning (VGG19)

## 📖 Project Overview
**GenderVision-CNN** is a deep learning–based computer vision project designed to classify **men and women** from facial images.  
The project leverages **transfer learning with a pretrained VGG19 model**, enhanced by **data augmentation and fine-tuning**, to achieve strong generalization on real-world images.

> ⚠️ This model predicts **perceived gender based on facial appearance**, not gender identity.

---

## 🎯 Objectives
- Build a robust **binary gender classification** system
- Apply **transfer learning** using VGG19
- Reduce overfitting with **data augmentation**
- Improve performance using **fine-tuning**
- Train and evaluate the model using **Jupyter Notebook**

---

## 🧠 Technologies Used
- Python  
- TensorFlow / Keras  
- Pretrained VGG19  
- CNN (Convolutional Neural Networks)  
- Data Augmentation  
- Jupyter Notebook  

---

## 📂 Project Structure

GenderVision-CNN/&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <br>
├── Men-Women.ipynb&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <br>
└── README.md

---

## 🔄 Data Augmentation
To improve model robustness and reduce overfitting, the following techniques are used:
- Rotation
- Zoom
- Width & Height Shift
- Horizontal Flip
- Rescaling

---

## 🧩 Model Architecture
- **Base Model:** VGG19 (pretrained on ImageNet)
- **Custom Layers:**  
  - Global Average Pooling  
  - Dense layers  
  - Dropout for regularization  
- **Fine-Tuning:** Last layers of VGG19 unfrozen

---

## 📊 Results
- Achieves high accuracy on validation data
- Generalizes well on unseen facial images
- Reduced overfitting due to augmentation & dropout

---

## 👩‍💻 Author

Kanika Rana
* 💼 Aspiring Data Scientist / ML Engineer

* 🔗 LinkedIn:
https://www.linkedin.com/in/kanika-rana-0681b4372