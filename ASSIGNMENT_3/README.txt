# DA5301W Assignment 3 — completed notebooks

This folder contains both parts of Assignment 3.

## Folder structure

- `InClass/data/census_income.csv`
- `InClass/src/eda_inclass.ipynb`
- `TakeHome/data/ames_housing.csv`
- `TakeHome/src/eda_takehome.ipynb`
- `environment.yml`
- `requirements.txt`

## Steps to run

1. Extract this folder into your repository, inside the `<ROLL_NO>_DA5301W` directory.
2. Open Anaconda Prompt or a terminal and change directory to `ASSIGNMENT_3`.
3. Create and activate the environment:

   ```bash
   conda env create -f environment.yml
   conda activate da5301w-assignment-3
   ```

   Alternatively, with an existing Python environment:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Launch Jupyter:

   ```bash
   jupyter notebook
   ```

5. Open `InClass/src/eda_inclass.ipynb`. Run **Kernel → Restart & Run All**.
6. Open `TakeHome/src/eda_takehome.ipynb`. Run **Kernel → Restart & Run All**.
7. Check that every question prints its requested variable and that all plots render.
8. Commit and push the `ASSIGNMENT_3` folder to your course repository.

## Notes

- The notebooks use relative data paths (`../data/...`), so keep the supplied folder structure unchanged.
- The notebooks use pandas, NumPy, Matplotlib and scikit-learn for PCA; seaborn is included in the environment as suggested by the assignment.
- All requested stored floating-point answers are rounded to four decimal places.
- Re-run both notebooks in your own environment before submission.
