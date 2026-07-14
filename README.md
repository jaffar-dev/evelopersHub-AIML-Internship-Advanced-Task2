# 🔄 Production Churn End-to-End ML Pipeline (Advanced Task 2)

## 🎯 Objective
To construct a highly reusable, clean, and production-ready Python pipeline designed to scale numerical attributes and encode categorical markers dynamically to output customer churn risk parameters.

## 🛠️ Methodology & Pipeline Stack
* **Feature Engineering**: Implemented `ColumnTransformer` to safely scale mathematical parameters via `StandardScaler` and parse strings via `OneHotEncoder` concurrently without data leakage.
* **GridSearchCV**: Optimized estimator limits across `RandomForestClassifier` configurations over a stratified validation boundary.
* **Serialization**: Exported the full trained state tree cleanly using `joblib` for immediate API integration capability.

## 📈 Key Results
* **Robustness**: The pipeline manages unknown categories seamlessly during testing configurations via `handle_unknown='ignore'`.
* **Deployment Ready**: Generates a self-contained `.pkl` binary object ready to parse raw application JSON requests immediately.