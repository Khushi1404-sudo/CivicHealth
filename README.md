# CivicHealth 🏥🌍
> **Context-Aware Physiological & Environmental Monitoring Platform**

CivicHealth bridges the gap between individual biometric monitoring and real-time urban environmental factors. By combining physiological data (Heart Rate, Blood Pressure, $SpO_2$) with localized pollution metrics ($PM_{2.5}$, $NO_2$), CivicHealth predicts health risks and provides explainable, actionable insights.

---

## 🚀 Key Features

* **Biometric & Environmental Fusion:** Integrates physiological readings with live air quality data from the WAQI API.
* **Predictive Health Analytics:** Leverages a Long Short-Term Memory (LSTM) neural network for time-series physiological forecasting.
* **Explainable AI (XAI) Chatbot:** Powered by Groq LPU-accelerated Llama-3.1 to translate complex health and environmental correlations into plain-English advice (sub-500ms response time).
* **Location-Aware Emergency Protocol:** Features an automated emergency SOS mechanism triggered during high-risk biometric or environmental anomalies.
* **Interactive Dashboards:** Historical vitals tracking and real-time urban pollution risk mapping.

---

## 🛠️ Tech Stack

* **Backend:** Python, Flask
* **Machine Learning / AI:** PyTorch / TensorFlow (LSTM Model), Groq API (Llama-3.1-8B)
* **External APIs:** WAQI (World Air Quality Index) API
* **Frontend:** HTML5, CSS3, JavaScript (Bootstrap / Chart.js)
* **Data Processing:** Pandas, NumPy

---

## 📊 System Architecture

```text
[ Vitals & Wearable Data ] ──┐
                             ├─► [ Flask Backend ] ──► [ LSTM Forecast Model ]
[ WAQI Air Quality API ]  ──┘         │
                                      ▼
                           [ Groq XAI Engine ] ──► [ CivicHealth Dashboard ]
