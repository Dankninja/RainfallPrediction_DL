# 🌧️ Rainfall Prediction Using Deep Learning (WeatherAUS Dataset)

This project predicts whether it will rain tomorrow using historical weather data from the WeatherAUS dataset. The model uses a deep neural network with batch normalization, dropout, and residual concatenation for improved learning and generalization.

---

## 📂 Repository Structure

| Folder | Description |
|--------|------------|
| `src/` | Contains the Jupyter notebook with preprocessing, training, and evaluation |
| `models/` | Contains trained model (.h5) and preprocessing pipeline (.joblib) |
| `report/` | Contains the final documentation submitted for evaluation |
| `data/` | Contains dataset used for model training (optional) |

---

## 🧠 Model Performance

| Metric | Value |
|--------|--------|
| Accuracy | 0.8455 |
| AUC Score | 0.8747 |
| Precision | 0.6752 |
| Recall | 0.5987 |

---

## 🚀 How to Run

1. Download or open the notebook in Google Colab.
2. Upload the dataset when prompted.
3. Run all cells sequentially.
4. The trained model and preprocessing joblib file will be saved automatically.

---

## 📦 Technologies Used

- Python  
- TensorFlow / Keras  
- Scikit-Learn  
- Pandas, NumPy  
- Google Colab  

---

## 📄 License

For academic and educational use only.
