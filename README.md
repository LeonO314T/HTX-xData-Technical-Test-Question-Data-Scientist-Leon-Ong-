# HTX xData Technical Assessment

This submission contains one executable Python notebook for the Model Prediction and Link Analysis tasks, the five supplied resale-price CSV files, the Python package requirements, and a presentation summarising the approach and findings.

## Package contents

- `HTX_xData_Technical_Assessment.ipynb` — EDA, Model Prediction Tasks I and II, Link Analysis Tasks I–III, code, outputs, visualisations, and explanations.
- `data/` — the four supplied resale-price CSV files used by the notebook. **The user has to add the dataset "06-resale-flat-prices-based-on-approval-date-2000-feb-2012.csv" on his own.**
- `requirements.txt` — pinned Python dependencies.
- `slides/HTX_xData_Technical_Assessment_Slides.pptx` — presentation for explaining the work.

## Setup and run

Use Python 3.12 and a CPU environment. A GPU is not required. From this folder, create and activate a virtual environment, install the dependencies, and launch Jupyter:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook
```

macOS/Linux:

```bash
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter notebook
```

Open `HTX_xData_Technical_Assessment.ipynb`, select the Python 3 kernel, then choose **Kernel → Restart Kernel and Run All Cells**. The notebook locates input files in the `data/` directory. Run cells from top to bottom so that the prepared datasets and graph variables are available to later sections.

## Method notes

The supplied date-based datasets are analysed separately because they cover different periods and use different date definitions. `remaining_lease` follows the requested formula `99 - (Year - lease_commence_date)`, which assumes a 99-year lease and gives a year-level estimate. The Link Analysis graph and GNN are recalculated using that feature. The `DummyRegressor` median baseline was removed from the Model Prediction comparison; the Link Analysis GNN results are reported without a median-baseline row.

The model-prediction tests use each dataset's latest three months as a chronological holdout. The GNN uses a seeded random 70%/15%/15% train/validation/test split on the transaction graph. Its transductive test results are an initial benchmark, not a future-forecast guarantee. The supplied records end in 2020, and all prices are nominal. Model associations and graph links do not establish causation.

## Public repository setup

To submit through a public GitHub repository, create an empty public repository, then run these commands from this folder after replacing the placeholders with your repository details:

```bash
git init
git add README.md requirements.txt HTX_xData_Technical_Assessment.ipynb slides data
git commit -m "Add HTX xData technical assessment"
git branch -M main
git remote add origin https://github.com/<username>/<repository>.git
git push -u origin main
```

Open the repository URL in a browser and confirm that the notebook, README, requirements, slides, and data folder are visible. Submit that URL as required by the test instructions.
