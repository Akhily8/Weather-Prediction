Features
Core variables: curated precipitation and temperatures from a wide, sparse schema for reliable modeling inputs.

Target: next-day maximum temperature created via a one-day shift to frame supervised learning.

Engineered features: monthly context stats, diurnal amplitude ratios, and rolling aggregates capturing seasonal structure.

Model: regularized linear regression for stability and interpretability under correlated predictors and noise.

Repository structure
data/: raw and processed daily station data (place source CSV here; see Setup).

src/: preprocessing, feature engineering, training, and evaluation scripts organized by task.

reports/: figures and evaluation summaries such as predictions and residuals.

Setup
Python packages: pandas, scikit-learn, numpy for data handling and modeling.

Input file: local_weather.csv with DATE as the index column under data/raw/.

Configuration: parameters for feature windows and regularization can be adjusted in training scripts.

Usage
Preprocess: handle missing values, compute the shifted target, and build monthly and rolling features.

Train: fit a ridge regression baseline with light regularization.

Evaluate: generate predictions and residual diagnostics on a recent hold-out period, and review error outliers.

Results
Tracks ordinary regimes closely and highlights larger residuals during abrupt shifts, providing a transparent baseline to iterate from.

Annual aggregations and daily slices validate data coverage and surface quality issues before modeling.

