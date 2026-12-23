# Iris Flower Classifier

A machine learning project that classifies iris flowers into three species (*setosa*, *versicolor*, and *virginica*) using `scikit-learn`.

## Dataset
Uses the built-in Iris dataset from `scikit-learn` (150 samples, 4 features: sepal length/width and petal length/width), split 80/20 into training (120) and testing (30) sets with `random_state=42`.

## Results
| Model | Test accuracy |
|---|---|
| Baseline (DummyClassifier) | 0.33 |
| k-NN (`n_neighbors=5`) | 1.00 |
| Decision Tree | 0.93 |

## Conclusion
I chose the **k-NN** model because it achieved the highest test accuracy (1.00) on the unseen test set, classifying all 30 samples correctly as shown in the confusion matrix and far outperforming the baseline (0.33).

## How to Run
1. Open `iris_starter.ipynb` in [Google Colab](https://colab.research.google.com).
2. Click **Runtime** → **Run all** to execute data exploration, train the models, and view the scatter plot and confusion matrix.
