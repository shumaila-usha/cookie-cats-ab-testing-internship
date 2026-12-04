# Cookie Cats A/B Testing

A statistical analysis project completed during my AI/ML internship at Solutionave.

## Project Goal
Compare player retention when a game gate is placed at level 30 versus level 40.

## Dataset
Cookie Cats dataset from Kaggle: cookie_cats.csv.

## Groups
- gate_30: 44,700 players
- gate_40: 45,489 players

## Analysis
- Explore the data and group sizes.
- Compare Day 1 and Day 7 retention.
- Calculate differences, confidence intervals, and p-values.
- Visualize the results.

## Main Findings
- Day 7 retention: 19.02% for gate_30 and 18.20% for gate_40.
- Day 7 retention was higher for gate_30 by about 0.82 percentage points.
- The Day 7 difference was statistically significant.
- The Day 1 difference was not statistically significant at the 5% level.

## Limitation
The group allocation check detected an imbalance that needs investigation before making a final business decision.

## How to Run
1. Install the packages listed in requirements.txt.
2. Download cookie_cats.csv and update the dataset path in the notebook.
3. Open the notebook in Jupyter and run the cells from top to bottom.

## Author
Shumaila Anwaar
