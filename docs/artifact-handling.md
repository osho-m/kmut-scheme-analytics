# Generated artifact handling

The repository contains notebook source, not the generated CSV files or the `kmut_models.pkl` model bundle referenced by `03_load_and_use_models.ipynb`.

Run `01_generate_dataset.ipynb` to create `kmut_dataset.csv`, then run `02_kmut_analysis.ipynb` to produce its documented CSV and JSON analysis outputs. Keep generated files outside commits unless there is a clear reason to version a small, reviewable sample.

`03_load_and_use_models.ipynb` uses Python's `pickle` module to load `kmut_models.pkl`. Only open a bundle created by this project or received from a trusted source: unpickling an untrusted file can execute code. If a bundle is unavailable, use the generator and analysis notebooks to explore the project rather than substituting an unknown download.

Keep generated artifacts beside the notebooks when running the existing relative-path examples.

## Check the batch prediction columns

The [analysis notebook](../02_kmut_analysis.ipynb) creates columns such as `district_enc` in memory. The `ml_cols` export list keeps `district` but omits `district_enc`. The [loader](../03_load_and_use_models.ipynb) indexes the exported CSV using the feature list saved with the model.

After loading a trusted bundle and reading `kmut_ml_dataset.csv` into `df_ml`, check for a mismatch before the `X_batch` cell.

```python
required = models["features_eligibility"]
missing = [name for name in required if name not in df_ml.columns]
print(missing)
```

If any encoded fields are missing, rebuild them with the bundle's fitted `label_encoders` and select columns in the saved feature order. Fitting a new encoder on a subset can assign different numbers to the same categories. The loader's `fillna(0)` handles missing values only after column selection succeeds.
