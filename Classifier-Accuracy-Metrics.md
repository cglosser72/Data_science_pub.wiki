# Classifier Accuracy Metrics
## Representing the Model
We will represent the model performance for a binary classifier pictorially using a diagram that is reminiscent of a Venn diagram.  The population consists of positive cases $P$ and negative cases $N$.  The model identifies a subset of the population as model positive, which is represented by those cases inside of a circle:

![Classifier Confusion Metrics](https://github.com/cglosser72/Data_science_pub/blob/main/class_accuracy/Fig1.png)

The tabular version of this is the confusion matrix:

![Confusion Matrix](https://github.com/cglosser72/Data_science_pub/blob/main/class_accuracy/Fig2.png)

If the model were perfect, the off-diagonal elements of this matrix would be 0 and the diagonal elements would match frequencies in the population exactly.  In practice, we would like to minimize the off-diagonal elements as much as possible.

While we can’t eliminate confusion entirely, it is certainly possible to prioritize the confusion cases based on stakeholder goals.  For instance, a model that is trying to detect skin cancer early from pictures would probably prioritize eliminating as many false negatives as possible, whereas a fingerprint analyzer might want to eliminate false positives.
## Precision
Precision is the percentage of model positives to population positives

$$P = \frac{T_P}{T_P+F_P}$$

![Confusion Matrix](https://github.com/cglosser72/Data_science_pub/blob/main/class_accuracy/Fig3.png)

A model that minimizes false positives will have an accuracy that is close to 100%.  Examples of models that would want a high accuracy are:
* Pregnancy Tests
* A model that matches suspect fingerprints to a database
## Recall (Sensitivity)
Recall is the ratio of true positives to population positives.

$$R = \frac{T_P}{T_P+F_N}$$

![Confusion Matrix](https://github.com/cglosser72/Data_science_pub/blob/main/class_accuracy/Fig4.png)

A model with high recall minimizes false negatives. Typically we want high recall in situations where inaction could have large negative consequences.  Examples of models in which you would want high recall are:
* A test for cancer or a rare disease
* Fraud detection

## Specificity
Specificity is the percentage of model negatives to true negatives. 

$$S = \frac{T_N}{F_P+T_N} $$

![Confusion Matrix](https://github.com/cglosser72/Data_science_pub/blob/main/class_accuracy/Fig5.png)

These are models that need to be certain of a negative result.
* A test for a highly communicable disease used as a public screen (e.g. COVID shutdown)
* Household threat detection, such as a radon monitor or a fire alarm
## F Scores
No model is a perfect representation of reality.   Therefore, optimizing one metric will typically result in the reduction in the performance of the other metrics listed here.  However it may be tree that the model needs to strike a balance between two or more performance metrics.  $F$ scores an attempt to do this with precision and recall.
The $F_1$ score of a model is defined to be the harmonic mean of the model’s precision and recall:

$$\frac{1}{F_1} = \frac{1}{2} \left(\frac{1}{R}+\frac{1}{P}\right)$$

The reason why we choose the harmonic mean is because the difference between the precision and the recall occurs in the denominator (e.g. TP is the same for both but we replace the false positives in the formula for precision with false negatives to create the formula for recall).

The more general case weights the recall contribution by a positive factor $\beta$:

$$\frac{1}{F_\beta} = \frac{1}{1+\beta^2} \left(\frac{\beta^2}{R}+\frac{1}{P}\right)$$ 

This is the standard formula for weighted F scores. If you want to think in terms of a weighted average, you can think of the coefficients $R$ and $P$ as weights.  However, since the formula for $F_\beta$ uses the harmonic mean, be careful in assigning any intuitive value to these weights.  Usually,  the intended purpose of the model must be carefully considered when choosing a weight for $F_\beta$.  When thinking about what $\beta$ to use, try to understand the tradeoff between recall and precision.  If the model needs to be more precise, use a small beta (less than 1).  If you have a greater concern about false positives, a large (>1) beta might be more appropriate.
