# Matching test points to curves with least squares

I wrote this [Jupyter notebook](python.ipynb) for the *Programming with Python* module at IU International University of Applied Sciences. The assignment has two parts: choose the best curve for each of four training series, then decide which new points are close enough to belong to one of those curves.

With the [included data](data/), the four series match **y48, y31, y30 and y40**, in that order. Of the 100 test points, **47 match a curve** and 53 fall outside the matching rule. This is a count of accepted points, not a measure of prediction accuracy.

## How a point gets a match

For each of the four y-columns in `train.csv`, the notebook compares 50 candidate curves from `ideal.csv` over 400 rows. It picks the curve with the smallest sum of squared errors and records the largest absolute error for that fit.

The second step uses that maximum error, rather than the sum. At the same x-coordinate, a test point qualifies if its distance from the curve along the y-axis is at most `√2 × maximum training error`. If several curves qualify, the closest one wins.

For example, the first point in `test.csv` has an x-coordinate of −5. Its distance from y40 is about 0.252, inside that curve’s tolerance of 0.706. The notebook keeps unmatched points in the output too, with no function assigned and an infinite deviation.

## Run the notebook

From the repository root, with a Python virtual environment active:

```bash
python -m pip install -r requirements.txt
jupyter notebook python.ipynb
```

Run the single cell from top to bottom. It runs the unit checks, prints the selected functions and displays the mapping table and Bokeh plots. The notebook expects the original CSV column names and matching x-values in the same row order for the training and candidate data.

The main workflow writes to `data.db` using pandas and SQLAlchemy. Look in the SQLite table `mapped_test_data` for the results. The database test uses `test.db`. Rerunning the notebook replaces tables with the same names.

## Coursework and data

Permission to publish the assignment and datasets still needs to be confirmed. Until then, the repository should remain private and the files should not be redistributed.
