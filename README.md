# Heart Disease Prediction Web App
URL: https://heart-predict-a8cjkvygyrta3bkrdruhie.streamlit.app/

An interactive **Streamlit-based machine learning application** that predicts the likelihood of heart disease using a trained **K-Nearest Neighbors (KNN)** classifier.  
The model uses clinical health metrics, applies preprocessing, and outputs a binary prediction indicating whether the user is at risk.

This project is designed for **easy deployment** on Streamlit Cloud, Render, or local execution.

## 📌 Features
- Predicts heart disease risk in real-time.
- Includes automated preprocessing using:
  - A saved **StandardScaler**
  - Column encoding logic
  - Expected feature alignment  
- User-friendly input interface using Streamlit widgets.
- Uses a trained KNN model built on structured medical data.
- Completely self-contained (no external database required).

## 📂 Project Structure

```
Heart-Predict/
│
├── app.py
├── requirements.txt
├── README.md
│
└── models/
    ├── knn_heart_model.pkl
    ├── heart_scaler.pkl
    └── heart_columns.pkl
```

### What each file does
- **app.py** — Main Streamlit interface + preprocessing + prediction.
- **knn_heart_model.pkl** — Trained KNN classification model.
- **heart_scaler.pkl** — StandardScaler used during model training.
- **heart_columns.pkl** — Ordered list of encoded+scaled feature columns, ensuring consistent input shape during inference.
- **requirements.txt** — Dependency list for deployment.
- **README.md** — Documentation (this file).

## 🚀 How to Run Locally

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/Heart-Predict.git
cd Heart-Predict
```

### 2. Install dependencies
Make sure you have Python 3.8+ installed.

```bash
pip install -r requirements.txt
```

### 3. Run the Streamlit app
```bash
streamlit run app.py
```

The app will open in your browser at:
```
http://localhost:8501
```

## 🌐 Deployment (Streamlit Cloud)

1. Push the entire project to GitHub.
2. Go to https://share.streamlit.io
3. Click **"New App"**
4. Select your repo & branch.
5. Set the **Main file path** to:
```
app.py
```
6. Deploy.

Streamlit Cloud automatically reads:
- `requirements.txt`
- your `.pkl` model files
- your app file

## 📊 Input Features

| Feature | Description |
|--------|-------------|
| Age | Age in years |
| Sex | M / F |
| ChestPainType | ATA / NAP / TA / ASY |
| RestingBP | Resting blood pressure |
| Cholesterol | Serum cholesterol |
| FastingBS | Fasting blood sugar > 120 mg/dl (0/1) |
| RestingECG | Normal / ST / LVH |
| MaxHR | Maximum heart rate achieved |
| ExerciseAngina | Y / N |
| Oldpeak | ST depression |
| ST_Slope | Up / Flat / Down |

All categorical features are one-hot encoded internally.

## 🧠 Prediction Logic
When the user clicks **Predict**, the app:

1. Collects all raw inputs.
2. Converts categorical features into one-hot encoded columns.
3. Adds any missing columns to match the training-time feature order.
4. Applies the saved scaler (`heart_scaler.pkl`).
5. Sends the processed data into the KNN model (`knn_heart_model.pkl`).
6. Displays:
   - 🔴 **High Risk** (prediction = 1)  
   - 🟢 **Low Risk** (prediction = 0)

## 📝 Requirements

```
streamlit
pandas
scikit-learn
joblib
```

## 🤝 Contributing
Pull requests are welcome.  
Feel free to open issues if you find bugs or want improvements.

## 📜 License
This project is released under the **MIT License**.
