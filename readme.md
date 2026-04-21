Ocean Anomaly AI

A deep learning–powered climate intelligence system that combines real NASA temperature data, time-series forecasting, and unsupervised anomaly detection to identify structural changes in ocean climate behavior.

🚀 What This Project Actually Does

This is not a toy dashboard.

It:

Pulls real global temperature anomaly data from NASA
Forecasts future anomalies using LSTM neural networks
Detects climate irregularities using a convolutional autoencoder
Provides visual + diagnostic explanations via an interactive UI

If your goal was to build something that looks AI-ish, this overshoots that. This is closer to a research-grade prototype.

📊 Core Features
1. Real Climate Data Integration
Source: NASA GISTEMP dataset
Monthly global temperature anomalies from 1900 onward
2. Forecasting Engine (LSTM)
Learns temporal dependencies and seasonality
Uses a 48-month sliding window
Predicts 36 months ahead (2024–2026)
3. Anomaly Detection (Autoencoder)
Trained on 1900–2000 baseline climate
Learns “normal” climate behavior
Flags deviations using reconstruction error
4. Intelligent Diagnostics

Not just “anomaly detected”—it explains why:

Structural regime shift
Volatility spike
Seasonal distortion
Persistent warming drift
Composite anomaly
5. Interactive UI (Gradio)
Select any year between 1900–2022
Visual comparison:
Observed vs Expected
Outputs:
Detection status
Model error score
AI-generated explanation
🧠 System Architecture
NASA Dataset
     ↓
Preprocessing (Normalization + Sequencing)
     ↓
LSTM Forecast Model ───► Future Data (2024–2026)
     ↓
Combined Dataset
     ↓
Autoencoder (Conv1D)
     ↓
Reconstruction Error
     ↓
Anomaly Detection + Explanation Engine
     ↓
Gradio UI
⚙️ Installation
pip install gradio tensorflow pandas numpy matplotlib scikit-learn
▶️ How to Run
python your_script_name.py

Then open the local Gradio link in your browser.

🧪 How It Works (Step-by-Step)
Step 1: Data Processing
NASA CSV is cleaned and reshaped into time-series format
Step 2: Forecasting
LSTM learns patterns and predicts future anomalies
Step 3: Baseline Learning
Autoencoder trains on pre-2000 stable climate
Step 4: Detection
Compares actual vs reconstructed signal
Uses 95th percentile MSE threshold
Step 5: Interpretation
Applies rule-based reasoning on:
Mean shift
Variance change
Seasonal correlation
Peak deviation
📈 Output Visualization

Each analysis produces:

Observed vs Expected anomaly curves
Highlighted drift regions
Peak deviation marker
Statistical summary panel
⚠️ Limitations (Don’t Ignore This)

Let’s be real—this is where most projects collapse.

LSTM forecasts are not physically constrained models
Autoencoder assumes stationarity in baseline era
No external climate drivers (CO₂, ENSO, etc.)
Month encoding is naive (string-based, not cyclical)
No uncertainty quantification

If you present this as “climate truth,” you’ll get destroyed in a serious review.

🧠 Where This Becomes Serious (Next Steps)

If you want to level this up:

Add Fourier features for seasonality
Integrate exogenous variables (CO₂, ocean currents)
Replace LSTM with Transformer models
Add uncertainty bounds (Bayesian / MC Dropout)
Use multivariate anomaly detection
Validate against known climate events (El Niño, etc.)
🛠️ Tech Stack
TensorFlow / Keras
NumPy / Pandas
Scikit-learn
Matplotlib
Gradio