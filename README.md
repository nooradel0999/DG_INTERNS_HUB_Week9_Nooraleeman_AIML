# DG_INTERNS_HUB_Week9_Nooraleeman_AIML

# 🚀 Week 9 — Deep Learning Fundamentals & Artificial Neural Networks (ANN)

**Author:** Nooraleeman Adel Al-shawesh

**AI/ML Internship — Week 9 Task** | Deadline: 8 December 2026
**Project:** Handwritten Digit Recognition using an Artificial Neural Network

---

## 📌 Project Overview
This project moves from traditional Machine Learning to Deep Learning by building,
training and evaluating a real Artificial Neural Network for multi-class classification:
recognizing handwritten digits (0–9) from 8×8 grayscale images (scikit-learn `digits`
dataset — a compact, beginner-friendly MNIST-style dataset).

## 📁 Repository Structure
```
week9_dl_package/
├── Week9_ANN_Report.docx      # Full report (all required sections)
├── Week9_ANN_Report.pdf       # PDF version of the report
├── Week9_ANN_Slides.pptx      # Presentation slides
├── Week9_ANN_Notebook.ipynb   # Complete runnable notebook
├── reflection_answers.md      # Weekly reflection questions & answers
├── digits_dataset.csv         # Dataset source (1797 × 65)
├── images/                    # 21 figures, screenshots & diagrams
├── models/                    # Saved trained models (joblib)
└── README.md
```

## 🧠 What Was Learned
- **Deep Learning basics:** AI vs ML vs DL, what a neural network is, real-world applications
- **NN components:** input/hidden/output layers, neurons, weights & bias, activation functions
  (ReLU, Sigmoid, Softmax), forward propagation, loss function, epochs, batch size
- **Full pipeline:** dataset selection → preprocessing → ANN building → training →
  evaluation → visualization

## 🛠️ Tasks Completed
| Task | Description | Result |
|------|-------------|--------|
| 1 | Prepare dataset | `digits`: 1,797 images, 64 features, 10 classes |
| 2 | Preprocessing | no missing values, StandardScaler, stratified 64/16/20 split |
| 3 | Build ANN | Model A: 64→128→10 ; Model B: 64→128→64→32→10 (ReLU + softmax, Adam) |
| 4 | Train model | 60 epochs; train/val accuracy & loss recorded; model saved |
| 5 | Evaluate | **Accuracy 0.9778 · Precision 0.9785 · Recall 0.9778 · F1 0.9776** + confusion matrix |
| 6 | Visualize | accuracy & loss curves; healthy learning, no serious overfitting |
| Bonus | 2 architectures | same test accuracy; deeper model converges faster, scales better with more data |

## 🚀 How to Run
```bash
pip install scikit-learn matplotlib numpy pandas joblib
jupyter notebook Week9_ANN_Notebook.ipynb
