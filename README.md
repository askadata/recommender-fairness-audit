# Fairness in Activity Recommendations

This audit examines group representation and disparities in synthetic IDOOU data. It compares logistic regression with Gaussian naive Bayes, applies AIF360 reweighing on training records and selects a decision threshold on validation data.

After reweighing, the absolute average odds difference fell from about 0.528 to 0.011. Balanced accuracy declined from 99.8% to 98.3%. These results apply to the synthetic evaluation sample.

## Selected files

- [step2_model_comparison.csv](step2_model_comparison.csv)
- [step5_before_after_metrics.csv](step5_before_after_metrics.csv)
- [images/step5_confusion_matrices.png](images/step5_confusion_matrices.png)

## Sources and reuse

Synthetic records can still form part of a protected course dataset. No separate distribution grant was found for the IDOOU records or templates. Only aggregate comparisons are included.

Developed by Sverker during Udacity coursework with assistance from OpenAI Codex. This portfolio selection omits the original teaching materials and full course submissions. [Course terms](https://www.udacity.com/en-US/legal/terms-of-use) apply to the educational content.
