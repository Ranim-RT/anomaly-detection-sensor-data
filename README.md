## Anomaly Detection in Industrial Sensor Data

### Description
Predictive maintenance pipeline on real industrial sensor 
data to detect anomalies and classify machine faults.

### Dataset
Pump Sensor Data — Kaggle
220,000 readings from 52 industrial sensors

### Tools
Python · Scikit-learn · Pandas · Matplotlib · NumPy

### What I did
- Cleaned and explored 220,000 sensor readings
- Applied K-Means clustering to segment operating regimes
- Trained One-Class SVM for anomaly detection
- Classified fault types (Normal/Broken/Recovering)
  using multi-class SVM
- Predicted equipment degradation with linear regression

### Key Results
- 3 operating regimes identified
- Anomalies successfully detected on unseen data
