# Corrections included

1. Added `model/categorical_encoders.pkl` with persistent LabelEncoder objects for all 9 categorical input columns.
2. Kept `model/label_encoder.pkl` exclusively for the `Default_Flag` target.
3. Updated `app.py` to apply saved categorical encoders before scaling and prediction.
4. Added explicit unknown-category validation.
5. Reorganized artifacts into `model/` and `data/` folders matching the app's expected paths.
6. Pinned scikit-learn to 1.6.1 in `requirements.txt` to match serialized artifacts.
7. Documented the existing post-outcome leakage risk (`Days_Past_Due`, `Recovery_Amount`) without silently changing the trained model.
