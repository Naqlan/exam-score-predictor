# 🎓 Student Exam Score Predictor

An end-to-end Machine Learning web application built with **Streamlit** and managed via **uv** that predicts student performance based on lifestyle habits.

---


## 📈 Optimization & Benchmarks (5-Fold CV)

| Model Rank | Predictive Model | RMSE | $R^2$ Score | Status |
| :---: | :--- | :---: | :---: | :--- |
| **1** | **Linear Regression** | **7.37** | **80.45%** | **Deployed** |
| **2** | **Random Forest Regressor** | 7.80 | 78.15% | Evaluated |
| **3** | **Decision Tree Regressor** | 8.76 | 72.38% | Evaluated |

*Takeaway: A simple Ordinary Least Squares (OLS) baseline yielded the highest generalization metrics, capturing over 80% of student score variance.*

---

## 🔍 Key Insights & Anomalies

* **Attendance & Sleep Volatility:** Dropping attendance (<56%) or sleep (<3 hours) pushes the linear model to extreme boundary limits, inducing major out-of-distribution prediction drops.
* **The Job Paradox:** Setting `part_time_job` to "No" decreases the prediction. Because the model is additive, a positive weight was assigned to working students, acting as a proxy for stronger baseline maturity and time-management skills in the dataset.
* **Leisure vs. Buffers:** High `netflix_hours` and `social_media_hours` act as strong negative weights, while solid `mental_health_rating` metrics directly buffer burnout fatigue.

---

## 🚀 Quick Start

```bash
uv sync                          # Sync local environment and dependencies
uv run streamlit run app.py      # Launch the web application dashboard