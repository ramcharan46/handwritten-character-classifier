# Handwritten Character Classifier — PRO-C123

Trains a scikit-learn logistic regression classifier with OpenML data and experiments with webcam images for prediction.

## Setup and usage

Use Python 3 and run commands from the repository root. A virtual environment keeps the project dependencies isolated.

Training depends on network access. The webcam preprocessing has misspelled Pillow calls and attributes that need correction before live prediction.

```sh
python -m pip install opencv-python numpy pandas seaborn matplotlib scikit-learn pillow
python Pro-C123.py
```

## Repository contents

- [Pro-C123.py](Pro-C123.py)
