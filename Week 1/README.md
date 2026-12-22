# Heart Disease Prediction: Week 1

## Dataset
UCI Heart Disease, Cleveland data (`ucimlrepo`, id=45): 303 patients, 13 input features. `ca` and `thal` contain a small number of missing values.
The target `num` (0 to 4) is binarized: 0 = no disease, 1 to 4 = disease.

## EDA Takeaways
1. Classes are fairly balanced: about 54% no disease and 46% disease.
2. Patients with asymptomatic chest pain show the highest disease rate (around 73%).
3. `thal`, `ca`, `exang`, and `oldpeak` tend to be higher with disease, while maximum heart rate trends lower.

## Preprocessing
Stratified 80/20 train/test split (`random_state=42`) before any fitting, followed by imputation and scaling/encoding fitted on the training split only to prevent leakage.

## How to Run
From the repository root (`F:\UCI-Heart-Disease-Modeling`), activate your virtual environment and install dependencies from `requirements.txt`:

```cmd
.venv\Scripts\activate.bat
pip install -r requirements.txt