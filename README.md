# 🌦️ Seattle Weather Prediction using Machine Learning

🚀 End-to-End Machine Learning Project | Data Cleaning → Modeling → Evaluation

---

## 📌 Project Overview
This project predicts whether it will rain based on historical weather data from Seattle. Using environmental features such as temperature, humidity, wind speed, and precipitation, machine learning models are trained to classify weather conditions as **Rain** or **No Rain**.

---

## 🎯 Objective
- Build a classification model to predict rainfall
- Analyse weather patterns using data exploration
- Compare machine learning models for performance

---

## 📊 Dataset
- Dataset: **Seattle Weather Dataset**
- Records: Daily weather observations

### Features:
- Date
- Precipitation
- Temp Max
- Temp Min
- Wind

### Target Variable:
- Weather (Rain / No Rain classification)

---

## ⚙️ Technologies Used
- Python 🐍
- Pandas
- NumPy
- Matplotlib & Seaborn
- Scikit-learn

---

## 🔄 Project Workflow

1. Data Loading  
   - Imported CSV dataset using Pandas  

2. Data Cleaning  
   - Checked missing values  
   - Converted data types  

3. Exploratory Data Analysis (EDA)  
   - Visualized weather distribution  
   - Analysed relationships between features  

4. Feature Engineering  
   - Converted weather into binary classification (Rain vs No Rain)  

5. Train-Test Split  
   - Split dataset into training and testing sets  

6. Feature Scaling  
   - Applied StandardScaler (for models requiring scaling)  

7. Model Training  
   - Logistic Regression  
   - Random Forest Classifier  

8. Model Evaluation  
   - Accuracy Score  
   - Confusion Matrix  
   - Precision, Recall, F1-score  

---

## 🤖 Models Used

### 🔹 Logistic Regression
- Simple baseline model  
- Good for binary classification  

### 🔹 Random Forest
- Ensemble learning method  
- Captures non-linear relationships  
- Provides better performance  

---

## 📈 Results

| Model | Accuracy |
|------|---------|
| Logistic Regression | ~85–90% |
| Random Forest | ~90%+ |

> Exact values may vary depending on train-test split

---

## 📌 Key Insights
- Higher precipitation strongly indicates rain  
- Temperature and wind also influence weather conditions  
- Random Forest performs better due to complex feature interactions  

---

## ⚠️ Important Learning
- Proper preprocessing improves model accuracy  
- Feature scaling is important for some models  
- Avoid data leakage (fit scaler only on training data)  

---

## 🚀 Future Improvements
- Time-series forecasting (ARIMA / LSTM)  
- Real-time weather prediction using APIs  
- Model deployment using Streamlit or Flask  
- Feature engineering for better accuracy  

---

## 📂 Project Structure

weather-prediction/
│
├── seattle-weather.csv  
├── weather_prediction.ipynb  
├── README.md  

---

## 💼 Author
**Jumma Mohammad Teli**  
Data Analyst | Machine Learning Enthusiast  

📌 GitHub: https://github.com/jumma786  
📌 LinkedIn: (Add your profile link)

---

## ⭐ Support
If you found this project useful, please give it a ⭐ on GitHub!
