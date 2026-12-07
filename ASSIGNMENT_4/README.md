# DA5301W – Assignment 4

## Overview

This folder contains the completed In-Class and Take-Home parts of Assignment 4. The In-Class work covers Support Vector Machines using the Census Income dataset. The Take-Home work covers Linear Regression using the Ames Housing dataset.

The notebooks were organised so that the data files are kept separately from the source notebooks. The original question descriptions and the required answer variable names have been retained. The solution code was added in the corresponding question cells, and the notebooks were run from top to bottom to check the answers and plots.

## Folder structure

```text
ASSIGNMENT_4/
├── README.md
├── environment.yml
├── requirements.txt
├── InClass/
│   ├── data/
│   │   └── census_income.csv
│   └── src/
│       └── svm_inclass.ipynb
└── TakeHome/
    ├── data/
    │   └── ames_housing.csv
    └── src/
        └── regression_takehome.ipynb
```

## Software and environment (Visual Studio Code)

The assignment is arranged to run directly in Visual Studio Code without changing the dataset paths. Keep the folder structure unchanged and open the **ASSIGNMENT_4** folder itself in VS Code (File → Open Folder).

### One-time setup

1. Install Python 3.12 and the VS Code extensions **Python** (`ms-python.python`) and **Jupyter** (`ms-toolsai.jupyter`). VS Code may recommend these extensions when the folder is opened.
2. Open Terminal → New Terminal in VS Code. Confirm that the terminal is in the `ASSIGNMENT_4` folder.
3. Create and activate a virtual environment:

   **Windows PowerShell:**
   ```powershell
   py -3.12 -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

   **macOS / Linux:**
   ```bash
   python3.12 -m venv .venv
   source .venv/bin/activate
   ```

4. Install all required packages and register the notebook kernel:
   ```bash
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   python -m ipykernel install --user --name DA5301W_py312 --display-name "Python (DA5301W_py312)"
   ```

### Running the notebooks

1. Open `InClass/src/svm_inclass.ipynb` or `TakeHome/src/regression_takehome.ipynb` in VS Code.
2. Click **Select Kernel** in the top-right corner and choose `Python (DA5301W_py312)` (or the `.venv` interpreter).
3. Select **Restart** and then **Run All**. The notebooks automatically locate their CSV files in the included `data` folders, so no manual path editing or CSV upload is needed in VS Code.

The notebooks also retain a Google Colab fallback: if a dataset cannot be found there, the notebook prompts for the relevant CSV upload.

A Conda environment file is also supplied. If Conda is preferred, create and activate it from the assignment folder:

```bash
conda env create -f environment.yml
conda activate DA5301W_py312
```

## In-Class: Support Vector Machines

The In-Class notebook is stored at `InClass/src/svm_inclass.ipynb`, and the Census Income data is stored in `InClass/data/census_income.csv`.

The data was first loaded with the column names provided in the assignment. Spaces around text values were removed, question marks were treated as missing values, and the numeric columns were converted to numeric data types. Rows containing missing values and duplicate rows were removed.

The income label was converted into a binary target, where 1 represents income above 50K and 0 represents income at or below 50K. The feature matrix was created after removing the income label, the census weight column and the duplicate education description. The categorical columns were one-hot encoded.

The data was divided into training, validation and test sets using stratification and the specified random state. A `StandardScaler` was fitted only on the training data and then applied to the validation and test data. This was done for the numeric columns, while the one-hot encoded columns were left unchanged.

A baseline classifier that predicts the lower income class for every person was evaluated first. A linear SVM was then trained and evaluated using accuracy, precision, recall and F1-score. The group-wise means and gaps were calculated to examine the relationship between income, sex and the other categorical features.

For the bias exercise, selection rates were calculated for the sex and race groups. A bias metric based on the difference between the highest and lowest group selection rates was implemented and checked using the test cases supplied in the notebook. The protected features and proxy features above the stated threshold were removed to form the fair feature set. The linear SVM was then trained on this reduced feature set, first without sample weights and then with reweighing weights calculated from the training-set distribution of sex and income. The three models were compared using test accuracy, F1-score and the two bias measures.

## Take-Home: Linear Regression

The Take-Home notebook is stored at `TakeHome/src/regression_takehome.ipynb`, and the Ames Housing data is stored in `TakeHome/data/ames_housing.csv`.

The identifier columns were removed and the remaining column names were converted to lower case, with spaces and slashes replaced by underscores. Houses with living area above 4,000 square feet were removed. Missing lot frontage values were filled using the median of the remaining houses, and missing garage construction years were replaced with the corresponding year built. Other missing text values were filled with `None`, while missing numeric values were filled with zero. The missing-value counts requested before filling were also recorded.

The sale price was used as the target, and the numeric columns were used as the features. The data was split into training, validation and test sets using the specified random state. A baseline based on the training-set mean was compared with a simple linear regression using living area, a multiple linear regression using all numeric features, and a regression model trained on log sale prices. The models were evaluated on the validation set using RMSE, MAE and R-squared.

The group-by exercise compared mean numeric feature values for the cheaper and more expensive halves of the dataset. Price and overall-quality gaps were then calculated for the categorical features, considering only groups with at least the minimum number of houses specified in the notebook.

For the bias exercise, the main model's prediction errors were grouped by neighborhood and sale condition. The mean error of each eligible group was calculated, and the bias metric was defined as the range between the largest and smallest group mean errors. The baseline, living-area model, multiple regression model and log-price model were compared on the test set. A bar plot was also created to show the neighborhood-wise mean test errors of the main model.

The bonus exercise added one-hot encoded columns for neighborhood and sale condition to the numeric feature matrix. Linear regression and log-price regression were fitted using this expanded feature set, and their validation metrics and test-set group bias were recorded for comparison.

## Checking the notebooks

Both notebooks were executed from top to bottom after the solution cells were completed. The supplied bias-metric checks passed, and the Take-Home notebook generated the requested neighborhood error plot.

