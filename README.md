# Zillow Zestimate Reliability Using Machine Learning

**Authors:** Dicky Chen and Sean Beckerle  

## Dataset

- **Source:** [Kaggle – Zillow Prize: Zillow’s Home Value Prediction](https://www.kaggle.com/competitions/zillow-prize-1/data)
- **Data files:** `train_2016.csv` and `properties_2016.csv`
- **Final dataset:** 90,191 transactions after cleaning and removing overlapping properties across data splits.

## Summary of Findings

Our project examined whether property characteristics could be used to predict when a Zestimate would differ from the actual sale price by more than 10%. We evaluated Logistic Regression, Random Forest, and Explainable Boosting Machine (EBM) across three different sets of predictors. All three models outperformed the majority-class baseline in terms of F1-score, with EBM using the expanded set of 18 predictors performing the best, achieving a test F1-score of 0.3666, ROC-AUC of 0.6833, and recall of 58.72%. We found that ZIP code, property age, and interactions between property characteristics were important contributors to the model's predictions. Although adding more predictors improved performance, the improvements were relatively modest. Overall, our findings suggest that property characteristics can help identify properties at greater risk of large valuation errors, but the model would be more appropriate as a preliminary screening tool rather than a definitive measure of Zestimate reliability.

## Installation

Install the required Python libraries using:

```bash
pip install -r requirements.txt
```

