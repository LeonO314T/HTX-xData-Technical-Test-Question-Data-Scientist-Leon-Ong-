# HTX xData Technical Assessment

This submission contains one executable Python notebook for Model Prediction Tasks I and II and Link Analysis Tasks I–III, the five supplied resale-price CSV files, the Python package requirements, and a presentation of the main findings.

## Package contents

- `HTX_xData_Technical_Assessment.ipynb` — EDA, prediction tasks, graph analysis, code, outputs, visualisations, and written interpretations.
- `data/` — the four supplied resale-price CSV files. **The user has to add the dataset "06-resale-flat-prices-based-on-approval-date-2000-feb-2012.csv" on his own.**
- `requirements.txt` — pinned Python dependencies.
- `slides/HTX_xData_Technical_Assessment_Slides.pptx` — plain-language presentation of methods and findings.

## Setup and run

Use Python 3.12 and a CPU environment. A GPU is not required. From this folder, create and activate a virtual environment, install the dependencies, and launch Jupyter:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\\Scripts\\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook
```

macOS/Linux:

```bash
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter notebook
```

Open `HTX_xData_Technical_Assessment.ipynb`, select the Python 3 kernel, then choose **Kernel → Restart Kernel and Run All Cells**. The notebook looks for the input files under `data/`. Run cells from top to bottom so prepared datasets and graph variables are available to later sections.

## Method notes

The five supplied CSVs are used for EDA, with `source_file` excluded as a data-origin label rather than a property or market factor. Registration-date and approval-date records are analysed separately because they cover different periods and use different date definitions. Reported remaining-lease values are retained; only missing values are estimated as `99 - (Year - lease_commence_date)`, assuming a 99-year lease and using a year-level estimate.

For Model Prediction Task I, the latest three months of each dataset are held out for testing. Up to 30,000 earlier rows are randomly sampled for training. For Link Analysis Task III, records are sorted by transaction month: the latest 15% form the final test set, and the earlier 85% is divided into training and validation sets. The test prices are hidden, but the GNN can see the full graph and test-row input features, so this is a transductive retrospective assessment rather than a fully forward-only forecast.

The supplied records end in 2020, and all prices are nominal. Results are initial historical benchmarks; model associations, feature importance and graph links do not establish cause and effect. Refresh the source data and revalidate the model before any current-market use.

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

Open the repository URL and confirm that the notebook, README, requirements, slides, and data folder are visible. Submit that URL as required by the test instructions.
