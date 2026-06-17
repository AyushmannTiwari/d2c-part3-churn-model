# Model Card

## Model Name

D2C Customer Churn Prediction Model

## Model Type

Logistic Regression

## Intended Use

Predict customers who may churn within the next 60 days.

## Input Data

* RFM features
* Support ticket features
* Web and app engagement
* Customer activity metrics

## Target

churn_next_60d

## Validation Performance

Accuracy: 0.8006

Precision: 0.7817

Recall: 0.7551

F1 Score: 0.7682

ROC AUC: 0.8718

## Important Features

1. Recency
2. Last Visit Days Ago
3. Monetary Value
4. Product Views
5. Sessions

## Limitations

* Behaviour may change over time.
* Model may not capture external business factors.
* Some customers require manual review.

## Ethical Considerations

* Do not deny services based on predictions.
* Do not discriminate against customer groups.
* Use predictions only for retention planning.

## Monitoring

Monitor:

* Prediction distribution
* Data drift
* Business outcomes
* API performance
* Model accuracy over time

Retraining should be considered when performance significantly declines.
