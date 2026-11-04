# Local environment

All three notebooks declare a Python 3.10 kernel. Create an isolated environment before running them so the notebook dependencies do not affect another project:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install numpy pandas matplotlib seaborn scikit-learn scipy jupyter
```

The generator imports only NumPy and pandas (plus the Python standard library). The analysis notebook additionally imports Matplotlib, seaborn, scikit-learn, and SciPy. The model-loader notebook needs NumPy, pandas, and scikit-learn.

Launch Jupyter from the repository root so the generated CSV and any model bundle resolve using the relative paths used in the notebooks:

```bash
jupyter notebook
```
