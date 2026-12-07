# Basel Rainfall Predictor

A Streamlit dashboard that estimates daily precipitation for Basel using a saved scikit-learn model. Select a date and enter mean temperature, relative humidity, and surface pressure to view the predicted rainfall and a summary of the model inputs.

## Features

- Interactive date and weather-input controls.
- Rainfall estimate displayed in millimeters, with a simple precipitation-status indicator.
- Model and feature lists loaded from the included joblib artifacts.
- Feature-distribution summary and raw inference payload.

## Requirements

Python and the packages listed in `requirements.txt` are required. Install them with:

```bash
python -m pip install -r requirements.txt
```

## Run locally

From the repository root:

```bash
streamlit run app.py
```

The app expects `weather_model.pkl`, `numerical_features.pkl`, and `categorical_features.pkl` in the same directory as `app.py`. These files are included in the repository.

## Training

`integrated.ipynb` contains the data preparation, training, and evaluation workflow. The included `weather_prediction_dataset.csv` is used by the notebook; the target is `BASEL_precipitation`. Run the notebook cells to train and save the model artifacts used by the app.

## Important note

The app's “Model Confidence” value is a heuristic based on the predicted rainfall amount; it is not a calibrated probability or a model-produced confidence score. Treat predictions as estimates, not official weather forecasts.
