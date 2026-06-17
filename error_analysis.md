# Error Analysis

The model was evaluated on the validation dataset to understand where prediction errors occurred and how they may affect business decisions.

## False Positives

False positives are customers predicted to churn but who actually remained active.

Potential causes:

* Temporary reduction in activity
* Seasonal buying patterns
* Incomplete behavioural signals

### Validation Examples

**CUST00027** — False Positive

* Predicted Churn Probability: 0.611
* Customer had a 100% return rate and low rating (1.0), which increased churn risk.
* Despite these signals, the customer remained active.

**CUST00100** — False Positive

* Predicted Churn Probability: 0.582
* Low activity and long time since last visit suggested churn.
* Customer did not churn during the target window.

**CUST00165** — False Positive

* Predicted Churn Probability: 0.633
* High recency value contributed to the churn prediction.
* Customer remained active.

**CUST00177** — False Positive

* Predicted Churn Probability: 0.558
* Moderate purchasing activity combined with inactivity indicators created a false alarm.

**CUST00226** — False Positive

* Predicted Churn Probability: 0.519
* Negative sentiment and return behaviour increased predicted risk.
* Customer was retained successfully.

---

## False Negatives

False negatives are customers predicted to remain active but who actually churned.

Potential causes:

* Sudden changes in customer behaviour
* External business factors
* Limited historical information

### Validation Examples

**CUST00093** — False Negative

* Predicted Churn Probability: 0.280
* Customer appeared healthy based on historical activity but churned unexpectedly.

**CUST00145** — False Negative

* Predicted Churn Probability: 0.303
* Recent activity created a positive signal, but the customer still churned.

**CUST00157** — False Negative

* Predicted Churn Probability: 0.158
* Strong recency and purchase frequency reduced the predicted risk.
* Customer churned despite positive behavioural signals.

**CUST00188** — False Negative

* Predicted Churn Probability: 0.162
* High monetary value and multiple purchases suggested loyalty.
* Customer still churned, indicating that value alone is not sufficient.

**CUST00267** — False Negative

* Predicted Churn Probability: 0.254
* Customer had moderate purchase history but churned during the prediction window.

---

## Business Impact

### False Positives

* Increased marketing and retention costs.
* Some discounts may be offered unnecessarily.

### False Negatives

* Lost customers and future revenue.
* Missed opportunities for proactive retention.

False negatives are generally more expensive because they represent customers who leave without intervention.

---

## Recommendation

The churn model should support business decision-making rather than replace human judgement.

High-value customers and uncertain cases should receive manual review before launching expensive retention campaigns.

The first 10 prediction errors from the validation dataset should be regularly monitored to improve future model versions.
