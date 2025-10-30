# AgroAdvisor 🌾

A machine learning-powered web application that helps farmers make data-driven agricultural decisions through crop yield prediction and optimal crop recommendation.

## Features

- **Yield Prediction**: Predict crop production based on state, crop type, area, and soil type
- **Crop Recommendation**: Suggest optimal crops based on soil parameters (N, P, K, pH, etc.)
- **Weather Integration**: Get weather forecasts for agricultural planning
- **Data Upload**: Upload and preview agricultural datasets

## Tech Stack

- **Backend**: Flask (Python)
- **ML Models**: Random Forest Regressor, Gaussian Naive Bayes
- **Frontend**: HTML, CSS, JavaScript
- **Data Processing**: Pandas, NumPy, Scikit-learn

## Model Performance

- **Yield Prediction**: 86.36% R² score (Random Forest)
- **Crop Recommendation**: 61% accuracy (Naive Bayes)

## Dataset

- 94,375+ agricultural records from Indian states
- Features: State, Season, Crop, Area, Production, Soil Type
