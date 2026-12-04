# ML Internship - Week 3: Train Two Models

This project is my Week 3 task for the Machine Learning internship at Yuva Intern. The goal is to train two models on the Titanic dataset, measure them with the right metrics, and compare them.

## Dataset
Titanic dataset, loaded with seaborn (`sns.load_dataset('titanic')`). The target is `survived` (0 or 1), so this is a classification problem.

## What the notebook covers
1. **Preprocessing:** missing values handled, text columns one-hot encoded, numeric columns scaled, and an 80/20 train/test split (same steps as Week 2)
2. **Model 1:** Logistic Regression, a simple and interpretable linear model
3. **Model 2:** Random Forest, an ensemble of decision trees that can capture non-linear patterns
4. **Evaluation:** accuracy, precision, recall and a confusion matrix for both models on the unseen test set
5. **Comparison:** both models side by side in a results table

## Results

| Model | Accuracy | Precision | Recall |
|---|---|---|---|
| Logistic Regression | 0.804 | 0.793 | 0.667 |
| Random Forest | 0.816 | 0.781 | 0.725 |

## Conclusion
Both models were trained on the same training split and tested on the same unseen data. In my results, Random Forest performed better, with an accuracy of 0.816 and a recall of 0.725. Recall matters here because it shows how many of the actual survivors were correctly found. Random Forest can capture non-linear patterns and interactions, such as how sex and class together affect survival, while Logistic Regression is simpler and easier to explain. The confusion matrices show where each model makes its mistakes. Overall, I would choose Random Forest because higher score.

## Metrics explained
- **Accuracy:** share of all predictions that were correct
- **Precision:** of the passengers predicted to survive, how many actually survived
- **Recall:** of the passengers who actually survived, how many the model found
- **Confusion matrix:** counts of correct and wrong predictions for each class

## Tools used
Python, pandas, seaborn, matplotlib, scikit-learn, Google Colab


## How to run
Open `ml-internship-week1.ipynb` in Google Colab or Jupyter Notebook and run all cells from top to bottom.

## Author
Chandhini Baskar
