# Handwritten Digit Recognition — Naive Bayes from Scratch (NumPy)

A handwritten digit classifier built from scratch with NumPy — no machine learning library for the classifier itself.

## What this project is

A machine learning course assignment (Northern Illinois University, Fall 2019). The task: read handwritten digits and predict which digit (0–9) each one is, using only NumPy and plain Python.

## The data

5,000 training digits and 1,000 test digits. Each digit is a 28 x 28 picture stored as text characters:

- `' '` (space) — background pixel
- `'+'` — gray pixel
- `'#'` — black (foreground) pixel

| File | What it is |
|---|---|
| `trainingimages` | 5,000 training digits, about 500 of each digit 0–9 |
| `traininglabels` | The correct answer for each training digit |
| `testimages` | 1,000 test digits, about 100 of each digit |
| `testlabels` | The correct answer for each test digit |
| `readme.txt` | The original dataset notes from the course |

## How it works

`Assignment1.ipynb` builds a Naive Bayes classifier step by step:

1. Count how often each pixel is on for each digit (0–9) in the training data.
2. Apply **Laplace smoothing** so no pixel ever gets a probability of zero.
3. For each test digit, pick the digit with the highest probability.
4. Check the answers with a **confusion matrix** to see which digits get mixed up.

## Result

**67.5% accuracy** on the 1,000 test digits. Simple pixel-counting Naive Bayes gets confused most often between digits that look alike — which is exactly what the confusion matrix shows.

## How to run it

1. Open `Assignment1.ipynb` in Jupyter Notebook.
2. Run all cells. Only NumPy is needed.
3. The last cells print the accuracy and the confusion matrix.

## Course

Northern Illinois University, Machine Learning, Fall 2019.
