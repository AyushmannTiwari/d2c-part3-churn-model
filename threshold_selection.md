# Decision Threshold Selection

The default classification threshold of 0.50 was selected for the initial model.

Business Justification:

* A lower threshold would identify more potential churners but increase false positives.
* A higher threshold would reduce unnecessary retention spending but may miss valuable customers.
* A threshold of 0.50 provides a balanced trade-off between precision and recall.

Future production systems should optimize the threshold based on campaign budget and retention costs.
