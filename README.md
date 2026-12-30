Question: How Do Injury Patterns Vary Across NFL Positions and Seasons, and How Accurately Can Previous Injuries Predict Player Availability?

Hypotheses:
H1: Quarterbacks sustain more injuries to their shoulders.
H2: Running backs overall sustain the most average injuries per player.
H3: Tree models outperform linear regression in predicting (numerical) injury report status scores.
H4: Injuries increase as the season progresses.

Dataset: https://www.kaggle.com/datasets/mansiaggarwal88/nfl-injury-reports-dataset-20092025?resource=download

Access: The dataset can be downloaded from Kaggle or accessed through the CSV file in this GitHub repository. The notebook loads the CSV file using its GitHub raw file URL.

Project Route:
This project combines exploratory data analysis, statistical analysis, and predictive modeling.
The project follows these steps:
Data loading and exploration
Data cleaning and standardization (mapping)
Feature engineering
Exploratory data analysis and visualization
Model training and evaluation
Hypothesis testing
Interpretation of results
Analysis of limitations and future improvements

Tools:
Python -> programming and data analysis
Google Colab -> notebook development and execution
Pandas -> data cleaning, grouping, and standardization
NumPy -> numerical calculations
Matplotlib -> data visualization
Scikit-learn -> machine learning models
GitHub -> project organization and data storage

Notebook link: AI in Data Science: NFL Injury Patterns and Predictions

Run instructions: 
Open the Google Colab notebook using the link above.
Load in all the required Python libraries (Pandas, NumPy, Matplotlib, and Scikit-learn)
Select Runtime and run all in Google Colab.
Review the generated visualizations, model scores, and analysis summary.
Note: A random state of 42 was used for the 60% training and 40% testing split to ensure reproducibility.

Key measured findings: 
H1: Shoulder Injuries by Position
Quarterbacks had the highest proportion of shoulder injury reports among the positions retained in the analysis.
Result: Supported within the analyzed positions.

H2: Average Injury Reports per Player
Wide receivers had the highest average number of injury reports per reported player rather than running backs.
Result: Not supported.

H3: Model Performance
Linear regression: 0.05099
Decision Tree: 0.03952
Random Forest: 0.05167
Random forest marginally outperformed linear regression, while the decision tree performed worse than the baseline.
All three models had relatively low R² scores, suggesting that previous injury type alone is a weak predictor of report status.
Result: Partially supported.

H4: Injuries Throughout the Season
The regression line for average weekly injury reports had a positive slope, indicating a general increase in injury reports as the regular season progressed.
Result: Supported.

Limitations:
Repeated injury reports may represent the same ongoing injury rather than separate injuries.
Sample sizes vary considerably across player positions.
Players who never appeared on injury reports are not represented in the dataset (healthy players).
Important variables such as age, playing time, workload, and medical injury severity are not accounted for.
NFL seasons differ in length and scheduling.
Converting report statuses into numerical scores assumes equal intervals between categories.
Previous injury type alone provides limited information for predicting report status.


File map:
ai-data-science
├── Paper
├── Google Colab Notebook
├── DATA_DOCUMENTATION.md
├── PROJECT_IDEA.md
├── README.md
├── figures
└── dataset

References: 
Python libraries: Pandas, NumPy, Matplotlib, Scikit-learn
Articles: 
- https://en.wikipedia.org/wiki/Health_issues_in_American_football
- https://www.profootballlogic.com/articles/nfl-injury-rate-analysis/
- https://pmc.ncbi.nlm.nih.gov/articles/PMC5825334/

AI disclosure: AI was used to fix errors in my code that I could not resolve and also used to revise this paper.
