# 🔥 Forest Fire Detection System

## Project Description

This project uses Deep Learning to detect whether an image contains fire or not. The model is trained using the EfficientNetB0 architecture and a forest fire dataset from Kaggle.

The system can classify images into:

- Fire
- Non Fire

It can also perform real-time fire detection using a webcam or video file.

---

## Technologies Used

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

---

## Dataset

Dataset used:

Forest Fire Dataset from Kaggle

Classes:

- Fire
- Non Fire

---

## Model

The project uses **EfficientNetB0** as the base model.

Features:

- Pre-trained on ImageNet
- High Accuracy
- Fast Training
- Good Performance on Small Datasets

---

## Project Workflow

1. Download Dataset
2. Prepare Images
3. Split Data into Train and Test Sets
4. Apply Data Augmentation
5. Train EfficientNetB0 Model
6. Evaluate Model Performance
7. Save Trained Model
8. Perform Real-Time Detection

---

## Outputs

The project generates:

- Trained Model File
- Accuracy Graph
- Loss Graph
- Confusion Matrix
- Classification Report

Saved Models:

```text
best_forest_fire_model.h5
final_forest_fire_model.h5
```

---

## Real-Time Detection

The trained model can detect fire from:

- Webcam
- Video Files

Output Example:

```text
Fire : 98.5%
```

or

```text
Non Fire : 97.2%
```

---

## Future Improvements

- Smoke Detection
- YOLOv8 Fire Detection
- Email Alerts
- Telegram Alerts
- Streamlit Dashboard
- Cloud Deployment

---

## Applications

- Forest Monitoring
- Disaster Management
- Wildlife Protection
- Industrial Safety
- Smart City Surveillance

---

## How to Run

Install Required Packages:

```bash
pip install tensorflow opencv-python numpy matplotlib seaborn scikit-learn kagglehub
```

Run the Project:

```bash
python fire_detection_master.py
```

---

## Conclusion

This project demonstrates how Deep Learning can be used to detect forest fires automatically. The system helps in early fire detection and can be expanded into a complete real-time fire monitoring solution.
