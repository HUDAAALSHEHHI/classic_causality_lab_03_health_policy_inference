🧠 Comprehensive Explanation

This experiment applies causal inference analysis to health data to estimate the real impact of a wellness program on blood pressure levels. By constructing a causal graph that defines relationships among variables such as age, exercise, diet, and participation in the program, the experiment moves beyond simple correlation toward identifying the true causal effect of intervention.
The data were synthetically generated to represent a realistic health population, allowing clear observation of how the treatment variable (program participation) influences the outcome variable (blood pressure) while controlling for confounders. The causal model is built using the DoWhy framework, which provides tools for identifying, estimating, and validating causal relationships.

✏️ Objective

To demonstrate how causal inference techniques can be used to isolate the genuine effect of a medical or policy intervention from the influence of other correlated variables. The experiment aims to help researchers develop the ability to analyze health and economic policies using quantitative, reproducible, and logically structured causal models.

📘 Results

The estimated causal effect of the health program on blood pressure was approximately −5.18, which closely aligns with the true effect embedded in the data generation process (−5). The negative value indicates that participating in the program led to a reduction in blood pressure levels, validating the effectiveness of the intervention. The small deviation between estimated and true values confirms the model’s precision and reliability.

📗 Notes

The causal graph was defined to capture realistic dependencies between lifestyle factors and blood pressure.

Random noise was added to mimic natural data variation and ensure model robustness.

The DoWhy framework successfully identified the true causal relationship using the backdoor adjustment method with linear regression.

The experiment can be extended to test different causal estimators such as propensity score weighting or doubly robust methods.

This workflow illustrates how causal inference can transform statistical models into decision-making tools for healthcare and economic research.
