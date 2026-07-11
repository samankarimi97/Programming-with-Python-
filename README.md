# Ideal Function Selection and Test Data Mapping

An academic Python project that selects ideal mathematical functions for a set of training data, maps test points to the selected functions, stores results in SQLite, and visualizes the data with Bokeh.

This project was completed for the **Programming with Python** module at **IU International University of Applied Sciences**. The repository preserves the original assignment logic and notebook-based implementation.

## Problem

The program works with three datasets:

- Training data containing an `x` column and multiple training-function columns
- Ideal-function data containing the same `x` values and candidate functions
- Test data containing `x` and `y` values to evaluate

For each training function, the notebook selects the closest ideal function using the least-squares criterion. A test point is assigned to a selected ideal function only when its deviation is within the assignment threshold based on the maximum training deviation and `sqrt(2)`.

## Approach

1. Load the training, ideal-function, and test datasets with pandas.
2. Store source data in a local SQLite database.
3. Select the best-fitting ideal functions by minimizing squared error.
4. Map eligible test points to the selected functions.
5. Store the mapped results in SQLite.
6. Visualize training data, test data, and selected functions with Bokeh.

## Main Classes

- `DatabaseManager` stores and retrieves pandas DataFrames using SQLite and SQLAlchemy.
- `FunctionSelector` applies the least-squares comparison and records maximum training deviations.
- `TestDataMapper` maps test points using the assignment's deviation rule.
- `DataVisualizer` creates Bokeh plots for the source data and selected functions.
- `TestFunctions` and `TestMappingCriteria` contain the original basic unit checks.

## Technologies

- Python
- pandas
- NumPy
- SQLAlchemy and SQLite
- Bokeh
- Jupyter Notebook
- `unittest`

## Project Structure

```text
Programming-with-Python-/
|-- python.ipynb       # Original implementation, checks, workflow, and plots
|-- requirements.txt   # Python dependencies
|-- README.md
`-- data/              # Original assignment datasets
    |-- train.csv
    |-- ideal.csv
    `-- test.csv
```

## Run Instructions

1. Create and activate a virtual environment.

```bash
python -m venv .venv
```

2. Install the dependencies.

```bash
python -m pip install -r requirements.txt
```

3. Create a `data` folder in the repository root and add the original assignment files:

```text
data/train.csv
data/ideal.csv
data/test.csv
```

4. Start Jupyter Notebook and run `python.ipynb`.

```bash
jupyter notebook
```

The notebook writes local SQLite files while running.

## Dataset Status

The three required assignment files are included under `data/` with their expected schemas. The notebook was verified against these files and completed without execution errors. Keep the repository private until permission to publish the assignment and datasets is confirmed.

## Limitations

- Results depend on the included assignment datasets and their expected column structure.
- The implementation is retained in one notebook cell because it reflects the original academic submission.
- The included checks are basic and do not provide comprehensive coverage.
- The notebook does not provide a command-line interface or reusable Python package.
- Publication also requires confirmation that the assignment and datasets may be shared publicly.
