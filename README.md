## About me

Hello, I'm Amanda Šabović, a data scientist with an astrophysics background from the
University of Bonn. I build and carefully evaluate machine learning models on complex,
noisy data: from image regression with neural networks to time-series forecasting
with gradient boosting.

In my master's thesis, I used deep learning to ask whether a neural network can read
a galaxy cluster's formation history from its X-ray image. My projects follow the same
approach: clear baselines, validation that avoids leakage, and uncertainty estimates
alongside the results.

I'm looking for a data science or machine learning role in the Bonn/Köln area.

*Astrophysikerin (Universität Bonn), auf der Suche nach einer Position im Bereich
Data Science / Machine Learning im Raum Bonn/Köln.*

**Tools:** Python (PyTorch, scikit-learn, LightGBM, Optuna, pandas, NumPy, Matplotlib)  · SQL · Git

**Certification:** Databases and SQL for Data Science with Python (IBM, Coursera)



## My projects

### Galaxy clusters in X-ray images (master's thesis)

I investigated how well a neural network can recover several measures of a
galaxy cluster's formation history, such as how early it reached half of its
final mass (z50) or how fast it grew, from simulated X-ray images together with
its mass and radius. Using z50 as the main example, the model reduced the
prediction error by about 25% compared with an estimate based on mass alone in
four of the five mass ranges I studied.

PyTorch · CNNs · Optuna · Cross-Validation · Uncertainty Estimation

[![Source Code & Results](https://img.shields.io/badge/Source_Code_%26_Results-GitHub-181717?logo=github&logoColor=white)](https://github.com/amanda99sa/galaxy-cluster-formation-cnn)



### Predicting tomorrow's temperature in Vancouver

I developed a LightGBM model to forecast temperature changes in Vancouver 24 hours ahead using historical hourly weather observations and 22 engineered features, including temperature, pressure, humidity, wind and cyclical time variables.

On a held-out test period, the model outperformed three forecasting baselines, achieving an RMSE of 2.09 K and reducing the prediction error by approximately 8% compared with the persistence baseline.

I evaluated performance across different forecast horizons, analyzed errors by hour and month, and estimated uncertainty using day-level bootstrapping.

The model is deployed through an interactive Streamlit dashboard featuring historical forecasts, residual analysis, feature importance and SHAP-based explanations of individual predictions.

LightGBM · Time Series Forecasting · Feature Engineering · Model Evaluation · SHAP · Streamlit


**Interactive Dashboard**

Explore historical temperature forecasts, model performance,
residual analysis, feature importance, and individual
predictions explained using SHAP.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://vancouver-weather-forecast-myaky4svuu9drfskowmuyq.streamlit.app/)
[![Source Code](https://img.shields.io/badge/Source_Code-GitHub-181717?logo=github&logoColor=white)](https://github.com/amanda99sa/vancouver-weather-forecast)
## Contact

[LinkedIn](https://www.linkedin.com/in/amanda-%C5%A1abovi%C4%87-426790215) · [email](mailto:s.amanda99@hotmail.com)
