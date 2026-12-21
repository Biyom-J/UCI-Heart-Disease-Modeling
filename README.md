# Heart Disease Prediction: Week 1

## Dataset
UCI Heart Disease, Cleveland data (`ucimlrepo`, id=45): 303 patients, 13 input features. `ca` and `thal` have a few missing values.
The target `num` (0 to 4) is made binary: 0 = no disease, 1 to 4 = disease.

## EDA takeaways
1. Classes are fairly balanced: 54% no disease, 46% disease.
2. Patients with asymptomatic chest pain had the highest disease rate (about 73%).
3. `thal`, `ca`, `exang` and `oldpeak` rise with disease; maximum heart rate falls.

## Preprocessing
Stratified 80/20 split (`random_state=42`), then median imputation and `StandardScaler`, both fitted on training data only.

## How to run
    pip install ucimlrepo pandas matplotlib seaborn scikit-learn jupyter
Open `notebooks/01_eda_preprocessing.ipynb` and run all cells.