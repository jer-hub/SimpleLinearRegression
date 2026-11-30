# Simple Linear Regression

A Jupyter notebook (created in Google Colab) that fits a simple linear regression between weekly study time and grades, then plots and predicts values.

## Features

- Small built-in data set: `LengthOfStudyTime` and `Grades` for eight observations
- Scatter plot, box plot, and correlation
- Ordinary least-squares fit with scikit-learn `LinearRegression`
- Prints coefficient, intercept, and score
- Predicts grades from new study times (and the reverse in later cells)
- Overlays the fitted line on the scatter plot

## Tech stack

- Python 3
- pandas, matplotlib, and scikit-learn

## Getting started

```bash
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install jupyter pandas matplotlib scikit-learn
jupyter notebook Simple_Linear_Regression.ipynb
```

You can also upload `Simple_Linear_Regression.ipynb` to Google Colab.

## Project structure

```text
Simple_Linear_Regression.ipynb
```

## Author

Jerwin A. Carreon (https://github.com/jer-hub)
