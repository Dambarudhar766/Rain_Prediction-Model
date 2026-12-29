# 🌧️ USA Rain Prediction Using Time Series and Random Forest

## 📌 Project Overview

The **USA Rain Prediction Model** is a Machine Learning project that predicts whether it will rain tomorrow based on historical weather data.

This project uses weather information collected across 20 different locations in the United States during 2024 and 2025. A Random Forest Classifier is trained using historical weather conditions and previous-day weather features to predict the possibility of rain.

The project follows a time-series-based approach by considering chronological weather records rather than randomly splitting the dataset.

## 🎯 Project Objectives

- Analyze historical weather data from different USA locations.
- Perform data preprocessing and feature engineering.
- Identify relationships between weather conditions and rainfall.
- Use previous-day weather information for prediction.
- Build a Random Forest Machine Learning model.
- Evaluate model performance using classification metrics.
- Predict whether it will rain on the next day.

## 📂 Dataset Information

**Dataset:** USA Rain Prediction Dataset 2024–2025

- Total Records: 73,100
- Locations: 20 USA locations
- Time Period: January 2024 – December 2025
- Target Variable: `Rain Tomorrow`

### Dataset Features

| Feature | Description |
|---|---|
| Date | Weather observation date |
| Location | USA weather location |
| Temperature | Temperature value |
| Humidity | Humidity percentage |
| Wind Speed | Wind speed |
| Precipitation | Rainfall measurement |
| Cloud Cover | Cloud coverage |
| Pressure | Atmospheric pressure |
| Rain Tomorrow | Target variable (0 or 1) |

**Target Variable:**
- `0` – No Rain
- `1` – Rain

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib
- Jupyter Notebook

## ⚙️ Machine Learning Algorithm

**Random Forest Classifier**

Random Forest is an ensemble Machine Learning algorithm that combines multiple decision trees to improve prediction performance.

In this project, the model uses:
- Current weather conditions.
- Previous day's weather conditions.
- Previous day's rainfall information.
- Month information.

## 🔄 Project Workflow

1. Import required Python libraries.
2. Load the weather dataset.
3. Convert the Date column into datetime format.
4. Group weather records by location and date.
5. Perform data preprocessing.
6. Create lag features using previous-day weather information.
7. Separate independent and dependent variables.
8. Split data chronologically into training and testing sets.
9. Train the Random Forest Classifier.
10. Predict rainfall.
11. Evaluate model performance.
12. Save the trained model using Joblib.

## 📊 Model Evaluation

The model is evaluated using the following metrics:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix

These metrics help evaluate how accurately the model predicts rainfall and identifies non-rainfall conditions.

## 📁 Project Structure

```text
USA-Rain-Prediction/
│
├── dataset/
│   └── usa_rain_prediction_dataset_2024_2025.csv
│
├── notebook/
│   └── rain_prediction.ipynb
│
├── model/
│   └── rain_prediction_model.pkl
│
├── README.md
│
└── requirements.txt
```

## 🚀 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/USA-Rain-Prediction.git
```

### Step 2: Navigate to Project Directory

```bash
cd USA-Rain-Prediction
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Run the Jupyter Notebook

```bash
jupyter notebook
```

Open `rain_prediction.ipynb` and execute the cells step by step.

## 📦 Requirements

Create a `requirements.txt` file:

```text
pandas
numpy
scikit-learn
matplotlib
seaborn
joblib
jupyter
```

## 🔮 Prediction Output

The model generates rainfall predictions for each available location.

Example:

| Location | Rain Prediction |
|---|---|
| New York | Rain |
| California | No Rain |
| Texas | Rain |
| Florida | No Rain |

*The above values are illustrative examples, not actual model results.*

## 🔮 Future Improvements

- Implement LSTM and ARIMA time-series models.
- Develop a real-time weather prediction system.
- Integrate live weather API data.
- Build a web application using Django.
- Improve prediction accuracy through hyperparameter tuning.
- Add interactive weather visualization dashboards.

## ⚠️ Limitations

- The model is trained on historical data from 2024–2025.
- Predictions depend on the quality of available weather records.
- The current implementation is a historical-data demonstration, not a live forecasting service.
- Future predictions require fresh weather observations and appropriate feature generation.

## 👨‍💻 Author

**Your Name**

GitHub: https://github.com/your-username

## 📜 License

This project is developed for educational and learning purposes. You can modify and improve it for further Machine Learning applications.
