#  Iris Flower Classification

Machine learning model that classifies Iris flowers into **setosa, versicolor, virginica** based on sepal and petal measurements.

## Dataset
Iris dataset, 150 samples, 4 features (sepal/petal length and width), 3 balanced classes.

## Approach
1. Data inspection and cleaning
2. EDA (pairplot, correlation heatmap)
3. Train/test split (80/20, stratified)
4. Models: K-Nearest Neighbors, Random Forest
5. Evaluation: accuracy, classification report, confusion matrix

## Results
| Model | Accuracy |
|---|---|
| KNN | 100% |
| Random Forest | 90% |

Key insight: petal length and width are the strongest separators of species; setosa is perfectly separable.

## Tech Stack
Python, Pandas, Matplotlib, Seaborn, Scikit-learn

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook work.ipynb
```

## Author
Rizwan | CodeAlpha Data Science Internship