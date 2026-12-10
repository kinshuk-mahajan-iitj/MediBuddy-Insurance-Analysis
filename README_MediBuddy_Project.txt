MEDIBUDDY INSURANCE ANALYTICS — COMPLETE CAPSTONE PACKAGE

CONTENTS
- index.html + data.js: interactive, client-side website and prediction demo. Keep these two files together.
- policy_analysis_data.csv: 1,338-row de-identified merged analysis dataset; policy numbers are excluded.
- MediBuddy_Capstone_Analysis.ipynb: reproducible analysis notebook. It reads policy_analysis_data.csv from the same folder; original Excel files are NOT required.
- MediBuddy_Complete_Project_Report.pdf: written analysis and modelling report.
- MediBuddy_Complete_Analysis_Dashboard.xlsx: Excel analysis workbook.
- MediBuddy_Capstone_Presentation.pptx: presentation deck.
- MediBuddy_age_pattern.png, MediBuddy_smoking_comparison.png, MediBuddy_model_comparison.png: charts generated/referenced by the analysis.
- MediBuddy_model.png, MediBuddy_smoker.png: supplementary project visuals.
- model_comparison.csv, final_model_metrics.csv and holdout_predictions.csv: created when the notebook is run.

RUN THE NOTEBOOK
1. Install Python 3.10+ and Jupyter.
2. Install dependencies: pip install pandas numpy matplotlib scikit-learn statsmodels scipy ipython jupyter openpyxl
3. Extract this ZIP. Keep the notebook and policy_analysis_data.csv in the same folder.
4. Start Jupyter from that folder, open MediBuddy_Capstone_Analysis.ipynb, and choose Kernel > Restart & Run All.
5. The notebook writes charts and evaluation CSVs into the same folder. Hyperparameter tuning can take several minutes depending on your computer.

OPEN THE WEBSITE
Open index.html in a modern browser. Keep data.js beside it. For hosting, upload all files in this folder to the repository root and enable GitHub Pages (Settings > Pages > Deploy from a branch > main > /(root)).

ASSIGNMENT COVERAGE
The project addresses all eight assignment questions: gender, average amount per policy, geography, dependents, BMI, smoking, age, and BMI-linked discounts. It also compares regression models and tunes/validates Gradient Boosting using five-fold cross-validation and a held-out test set.

IMPORTANT INTERPRETATION / LIMITATIONS
The source target column is named “charges in INR”, but its currency/unit and whether it represents company expenditure, claims paid, or another charge measure have not been independently authenticated. The dataset has no policy acceptance outcomes, premiums, claim dates, diagnoses, coverage limits, or insurer payment fields. Segment differences and regression coefficients are associations, not causal effects. The dataset cannot establish eligibility barriers, whether separate geographic products are required, or whether BMI discounts are actuarially sound. The model is an educational benchmark and must not be used to accept/reject applicants or set real premiums. Real deployment requires independent validation, legal/regulatory review, fairness assessment, privacy/security controls and data-owner approval.

DATA PRIVACY
The public website package uses a de-identified merged dataset and excludes policy numbers. Confirm you have permission to publish the remaining row-level attributes before making the repository public. Do not upload the original source Excel files publicly unless you have explicit authorization.
