# Generated artifact handling

The repository contains notebook source, not the generated CSV files or the `kmut_models.pkl` model bundle referenced by `03_load_and_use_models.ipynb`.

Run `01_generate_dataset.ipynb` to create `kmut_dataset.csv`, then run `02_kmut_analysis.ipynb` to produce its documented CSV and JSON analysis outputs. Keep generated files outside commits unless there is a clear reason to version a small, reviewable sample.

`03_load_and_use_models.ipynb` uses Python's `pickle` module to load `kmut_models.pkl`. Only open a bundle created by this project or received from a trusted source: unpickling an untrusted file can execute code. If a bundle is unavailable, use the generator and analysis notebooks to explore the project rather than substituting an unknown download.

Keep generated artifacts beside the notebooks when running the existing relative-path examples.
