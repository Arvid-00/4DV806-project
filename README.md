# 4DV806 – Visual analytics of airline passenger satisfaction

Course project for 4DV806 (Advanced visualization), LNU. The project builds an interactive visual analytics interface based on a 2D projection of airline passenger survey data.

## Data

[Airline Passenger Satisfaction](https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction) (Kaggle). Place `train.csv` and `test.csv` in the `data/` folder.

## Contents

| File | Description |
|---|---|
| `task3_projections.ipynb` | Task 3: comparison of t-SNE, MDS and Isomap with Euclidean, Manhattan and cosine distances, including evaluation and the final technique selection |
| `data/` | The dataset (train and test CSV files) |

## Running the notebook

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
jupyter notebook task3_projections.ipynb
```

A full run takes a few minutes, mostly for MDS.
