Features
Core Variables: Curated precipitation and temperature data from a wide, sparse schema → reliable modeling inputs.

Target: Next-day maximum temperature, created via a one-day shift for supervised learning.

Engineered Features:

Monthly context statistics 📊

Diurnal amplitude ratios 🌙☀️

Rolling aggregates to capture seasonal structure 🌱🍂

Model: Regularized Linear Regression → stable, interpretable, and robust to correlated predictors & noise.


Repository Structure
data/       → raw & processed daily station data (place source CSV here)
src/        → preprocessing, feature engineering, training, evaluation scripts
reports/    → figures, evaluation summaries (predictions & residuals)


⚙️ Setup

Python Packages: pandas, scikit-learn

Input File: data/raw/local_weather.csv with DATE as index

Config: Adjustable parameters → feature windows & regularization strength


🚀 Usage

Preprocess → handle missing values, compute shifted target, build features

Train → fit a ridge regression baseline with light regularization

Evaluate → predictions, residual diagnostics, error outliers


📊 Results

✅ Tracks ordinary regimes closely

⚡ Highlights larger residuals during abrupt shifts

🧭 Provides a transparent baseline for iteration and future non-linear models

📑 Annual aggregations & daily slices validate coverage & surface quality issues
