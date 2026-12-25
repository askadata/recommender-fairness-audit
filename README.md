# Fairness in Activity Recommendations

This audit examines group representation and disparities in synthetic IDOOU data. It compares logistic regression with Gaussian naive Bayes, applies AIF360 reweighing on training records and selects a decision threshold on validation data.

After reweighing, the absolute average odds difference fell from about 0.528 to 0.011. Balanced accuracy declined from 99.8% to 98.3%. These results apply to the synthetic evaluation sample.

## Selected files

- [step2_model_comparison.csv](step2_model_comparison.csv)
- [step5_before_after_metrics.csv](step5_before_after_metrics.csv)
- [images/step5_confusion_matrices.png](images/step5_confusion_matrices.png)

