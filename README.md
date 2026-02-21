# ⏳ Optimal Time Lag Selection for GRU and LSTM Models

## 📌 Project Overview
This project focuses on identifying the optimal time delay (time lag) for improving the performance of deep learning models including GRU and LSTM in time-series forecasting.

Selecting the correct time lag is a critical step in sequence modeling, directly impacting model accuracy and stability.

---

## 🎯 Objective
To determine the best historical window size (time delay) for:

- GRU (Gated Recurrent Unit)
- LSTM (Long Short-Term Memory)

and evaluate their performance under different lag configurations.

---

## 🧠 Methodology
- Data preprocessing and normalization
- Creation of multiple lag-based input sequences
- Training GRU and LSTM models with varying time delays
- Performance evaluation using metrics such as:
  - RMSE
  - MAE
  - R² Score

---

## 📊 Key Findings
- Model performance significantly varies with time lag size.
- Optimal lag improves convergence stability.
- GRU demonstrated faster convergence in some configurations.

---

## 🛠 Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Scikit-learn
- Matplotlib

---

## 🚀 How to Run
1. Install required libraries:
   ```bash
   pip install -r requirements.txt

👩‍💻 Author
Sara Haghbayan
AI & Spatial-Temporal Modeling Researcher
