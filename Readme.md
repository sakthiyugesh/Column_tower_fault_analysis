## 🛠 Tech Stack

- Python
- NumPy, Pandas
- Seaborn, Matplotlib
- TensorFlow / Keras (Autoencoder)
- Shelve (state persistence)

---

## Autoencoder-Based Fault Detection

An Autoencoder was trained on normal operating data and used for online monitoring.

### Observations
- Bottom vacuum showed earliest drift
- Bed-4 temperature increased as a secondary effect
- ΔP increased consistently during fault progression

### Outcome
The model successfully detected anomalies and highlighted dominant root-cause variables using reconstruction residuals.


## ⚠️ Important Note on Root Cause

The model highlights the **most deviating variable**, not absolute physical root cause.

For true root-cause diagnosis:
- **Temporal ordering of deviations** must be considered
- Earliest drifting signal often represents the initiating fault
- Largest residual often represents the most affected variable

This distinction is critical in real industrial deployments.

##  Potential Extensions

- Lagged-feature–based root cause analysis
- LSTM or Temporal Autoencoders
- Fault classification across multiple scenarios
- Online dashboards for real-time monitoring
- Digital twin integration

## 📌 Disclaimer

This project is a **research and learning prototype** inspired by real industrial behavior.
It is not intended to replace plant control or safety systems.


## 👤 Author

Chemical Engineer | Machine Learning Enthusiast  
Focused on **Industrial AI, Process Monitoring, and Fault Detection**


⭐ If you find this useful, feel free to star the repo or share feedback.