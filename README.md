# 🏡 California House Price Prediction API

[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)

A production-ready **FastAPI** application that serves a **Random Forest Machine Learning model** trained on the California housing dataset. It provides endpoints for single house price predictions (with input validation) as well as bulk predictions via CSV file uploads.

This project was built as part of learning FastAPI from the *Code with Sagar* YouTube tutorial, with additional enhancements for production readiness, code quality, and optimized model file sizes.

---

## ✨ Features

- **🚀 High Performance**: Built on FastAPI, leveraging ASGI for asynchronous request handling.
- **🎯 Single Predictions**: Predict a single house price by providing neighborhood features. Returns the predicted price and a confidence range based on model error.
- **📊 Bulk Predictions**: Upload a CSV file containing house features, and receive a downloadable CSV containing predictions.
- **🛡️ Data Validation**: Auto-validates input fields (e.g., latitude, longitude, and positive bounds) using Pydantic.
- **🏥 API Health Check**: Endpoint to inspect API status, model details, feature names, and Mean Absolute Error (MAE).
- **📝 Interactive Documentation**: Auto-generated interactive API docs using Swagger UI (`/docs`) and ReDoc (`/redoc`).

---

## 🛠️ Tech Stack & Libraries

- **Framework**: FastAPI (Pydantic v2)
- **ASGI Server**: Uvicorn
- **Machine Learning**: Scikit-Learn (Random Forest Regressor)
- **Data Manipulation**: Pandas
- **Serialization**: Joblib (with gzip compression level 3)

---

## 📂 Project Structure

```text
├── main.py                   # FastAPI Application (API endpoints, Pydantic schemas)
├── train.py                  # Model training and serialization script
├── explore.py                # Script for dataset exploration
├── house_model.joblib        # Trained Random Forest Model (Compressed, ~31MB)
├── house_features.joblib     # Serialized list of feature column names
├── requirements.txt          # Python dependencies
├── .gitignore                # Git exclude list
└── README.md                 # Project documentation
```

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/abhishek-shri21/House_price_Api.git
cd House_price_Api
```

### 2. Set Up Virtual Environment
Create and activate a python virtual environment:
```bash
# Windows
python -m venv venv
.\venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the API Server
Start the Uvicorn server:
```bash
uvicorn main:app --reload
```
The API will be available at **`http://127.0.0.1:8000`**.

---

## 📖 API Documentation & Endpoints

Once the server is running, navigate to:
- **Swagger UI**: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
- **ReDoc**: [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)

### 1. Root Endpoint
- **URL**: `GET /`
- **Description**: Returns welcome message and status.
- **Sample Response**:
  ```json
  {
    "message": "California house prediction api",
    "status": "running",
    "endpoint": "send POST request to /predict"
  }
  ```

### 2. Health & Model Details
- **URL**: `GET /health`
- **Description**: Inspect model name, expected features, and target accuracy (MAE).
- **Sample Response**:
  ```json
  {
    "status": "running",
    "model": "RandomForestRegressor",
    "features": ["MedInc", "HouseAge", "AveRooms", "AveBedrms", "Population", "AveOccup", "Latitude", "Longitude"],
    "avg_error": "$39,000"
  }
  ```

### 3. Predict Single House Price
- **URL**: `POST /predict`
- **Headers**: `Content-Type: application/json`
- **Request Body**:
  ```json
  {
    "MedInc": 3.87,
    "HouseAge": 28.0,
    "AveRooms": 5.23,
    "AveBedrms": 1.05,
    "Population": 1100.0,
    "AveOccup": 2.5,
    "Latitude": 36.77,
    "Longitude": -119.41
  }
  ```
- **Response**:
  ```json
  {
    "predicted_price": "$223,500",
    "predicted_price_short": "$2.24 hundred thousands",
    "confidence_range": "$184,500 to $262,500"
  }
  ```

### 4. Bulk Predictions (File Upload)
- **URL**: `POST /predict-file`
- **Content-Type**: `multipart/form-data`
- **Body**: Upload a CSV file containing columns for all 8 features.
- **Description**: Automatically processes the CSV and returns a downloadable CSV file containing the original columns plus a new column: `PredictedPriceUSD`.
- **Sample Curl Command**:
  ```bash
  curl -X POST "http://127.0.0.1:8000/predict-file" -F "file=@your_input_data.csv" --output predictions.csv
  ```

---

## 🧠 Machine Learning Model Info

The model is trained on the **California Housing** dataset using **Scikit-Learn's RandomForestRegressor**.

- **Total Records**: ~20,640 blocks
- **Train/Test Split**: 80% / 20%
- **Evaluation Metrics**:
  - **Mean Absolute Error (MAE)**: ~0.39 (corresponds to **$39,000** average prediction error).
  - **Model File**: Saved to `house_model.joblib`. Compressed using joblib `compress=3` to reduce size by **77%** (from 138MB down to 31MB), making it safe for Git commits.

### Retraining the Model
If you'd like to retrain the model locally, run:
```bash
python train.py
```

---

## 🙌 Credits
Special thanks to **Code with Sagar** for the excellent FastAPI learning resource!
