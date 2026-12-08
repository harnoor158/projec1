# SpaceX Falcon 9 First Stage Landing Prediction
**IBM Applied Data Science Capstone Project**  
**Author:** Harnoor Singh

## 1. Executive Summary
This project studies SpaceX Falcon 9 first-stage landing outcomes and describes an end-to-end data-science workflow for predicting whether a first stage will land successfully. The workflow covers data collection from the SpaceX REST API and public web sources, data wrangling, SQL and visual exploratory data analysis, geospatial exploration with Folium, an interactive Plotly Dash dashboard, and supervised machine-learning classification.

The project summary supplied by the author reports an overall landing success rate of approximately **67% (60 successful outcomes among 90 launches)**. It also reports **83.33% test accuracy** for each of four tuned classifiers. Decision Tree and SVM are identified as the strongest cross-validation performers, with reported scores in the approximate range of 84.6%–88.9%.

> **Report scope:** This report is based on the project description, repository layout, methods, and numerical findings supplied by the author. Raw datasets, executed notebooks, model outputs, confusion matrices, and dashboard screenshots were not provided for independent verification. Numerical results are therefore author-reported and should be checked against the final notebook outputs before submission.

## 2. Introduction and Business Understanding
SpaceX's Falcon 9 launch system is designed around a recoverable first stage. Reusing this stage can lower launch costs compared with discarding it after every launch. The project asks whether historical Falcon 9 launch data can be used to estimate the likelihood of a successful first-stage landing.

The task is framed as **binary classification**: historical launch information is used to learn patterns associated with landing outcomes, and a trained classifier estimates the outcome for a launch record. The model is an analytical support tool, not a replacement for engineering assessment or operational safety procedures.

## 3. Project Objectives
- Collect Falcon 9 launch data from the SpaceX REST API and supplementary public web sources.
- Clean and transform the collected data into a structured dataset for analysis and modeling.
- Use SQL queries and visualizations to explore relationships between launch attributes and landing outcomes.
- Map launch sites and examine their geographic context using Folium.
- Build an interactive dashboard for exploring launch records and outcomes.
- Train, tune, and compare classification models using appropriate evaluation measures.

## 4. Data Collection and Preparation
### Data collection
The API workflow uses the SpaceX REST API v4, Python's `requests` library, and Pandas normalization tools to retrieve and structure launch information. A web-scraping workflow supplements the API data with launch information from Wikipedia tables using BeautifulSoup. Records from different sources should be checked for duplicates, inconsistent labels, and differences in definitions.

### Data wrangling
The supplied methodology identifies missing-value handling, treatment or removal of irrelevant fields, and creation of a binary target variable named `Class` representing the landing outcome. The exact imputation rules and complete feature list should be confirmed against the executed notebook.

Data-quality checks should include missing values, consistent categorical labels, duplicate records, target encoding, and protection against target leakage. Preprocessing steps should be fitted using training data only where appropriate.

## 5. Exploratory Data Analysis
The project uses SQL, Matplotlib, and Seaborn to investigate how launch characteristics relate to first-stage landing outcomes. The SQL notebook uses SQLite and operations such as `GROUP BY`, `MIN`, `MAX`, `SUM`, and `COUNT` to summarize launches by site, orbit, or other categories.

The visualization notebook includes scatter plots, bar charts, and line charts. The supplied summary reports that landing success became more common at higher flight numbers and with newer booster blocks, particularly Block 5. It also reports high observed success rates for several orbit categories. These patterns should be interpreted alongside the sample size in each category.

Variables of interest include flight number, booster block, launch site, orbit, and payload information.

## 6. Geospatial Analysis
The geospatial notebook uses Folium to display launch-site locations on an interactive map. `MarkerCluster` can group nearby markers, while proximity circles can visualize geographic context around a launch site. The supplied summary does not provide measured distances or buffer-analysis statistics, so such values should only be added if they appear in the executed notebook.

## 7. Interactive Dashboard
The repository plan includes a Plotly Dash application for interactive exploration. Dropdown filters and range sliders allow users to inspect subsets of launch records, while Dash callbacks connect selections to updated visualizations. The dashboard complements the notebooks by providing an accessible interface for exploring selected results.

## 8. Predictive Modeling
The project treats landing prediction as supervised binary classification. The supplied methodology identifies `StandardScaler` for feature scaling where appropriate and `GridSearchCV` for hyperparameter tuning.

Four classifiers are listed:
- Logistic Regression
- Support Vector Machine (SVM)
- Decision Tree
- K-Nearest Neighbors (KNN)

Evaluation measures identified in the project methodology include accuracy, precision, recall, F1-score, and confusion matrix. Accuracy measures the proportion of correct predictions; precision and recall provide further information about positive predictions and missed positive cases; F1-score balances precision and recall.

### Author-reported model results

| Classifier | Reported test accuracy | Reported note |
|---|---:|---|
| Logistic Regression | 83.33% | Tuned classifier |
| Support Vector Machine | 83.33% | Among strongest cross-validation performers |
| Decision Tree | 83.33% | Among strongest cross-validation performers |
| K-Nearest Neighbors | 83.33% | Tuned classifier |

The supplied summary does not include each model's exact hyperparameters, split size, individual cross-validation score, or confusion-matrix values. These details are not inferred here. Model selection should consider precision, recall, F1-score, class balance, and the costs of false predictions—not accuracy alone.

## 9. Key Findings and Interpretation
| Finding | Author-reported result |
|---|---|
| Overall landing outcome | Approximately 67% success: 60 successful landings among 90 launches |
| KSC LC-39A | 76.9% reported success rate |
| VAFB SLC-4E | 76.9% reported success rate |
| CCAFS SLC-40 | 60.0% reported success rate |
| Flight number and booster | Higher success reported with higher flight numbers and newer booster blocks, especially Block 5 |
| Orbit categories | ES-L1, GEO, HEO, and SSO reported as 100% observed success in the analyzed sample |
| Predictive models | All four tuned classifiers reported at 83.33% test accuracy |

These percentages are sample-based descriptive statistics. An orbit category with 100% observed success may have few examples, so the result is not a guarantee of future success. Associations do not prove causation.

## 10. Conclusion and Future Work
This capstone demonstrates an end-to-end data-science workflow applied to Falcon 9 first-stage landing prediction. It combines data acquisition, preparation, SQL and visual exploration, geospatial mapping, dashboard development, and machine-learning classification. The supplied results indicate useful patterns in historical launch data and a reported test accuracy of 83.33% for the four compared classifiers.

Future improvements include adding newly available launch records, validating every reported statistic against the final cleaned dataset, publishing full precision/recall/F1 and confusion-matrix results, evaluating class imbalance, using stratified splitting where appropriate, and documenting reproducible dashboard deployment steps.

## 11. Tools and Repository Structure
The proposed repository separates data, notebooks, the dashboard application, and report materials:
- `data/`: CSV datasets used for analysis and dashboarding.
- `notebooks/`: API collection, web scraping, wrangling, SQL EDA, visualization, geospatial analysis, and machine learning.
- `dashboard/spacex_dash_app.py`: interactive Plotly Dash application.
- `requirements.txt`: Python dependencies.
- `README.md`: project overview, methodology, findings, and run instructions.
- `presentation/`: final report and presentation materials.

Dependencies listed in the project plan include pandas, numpy, requests, beautifulsoup4, matplotlib, seaborn, folium, dash, plotly, scikit-learn, and ipython-sql.

Typical setup commands:
```bash
pip install -r requirements.txt
python dashboard/spacex_dash_app.py
```

The exact filenames and contents should match files actually committed to the repository. A recommended directory layout is not proof that every listed file has already been created or executed.

## 12. References and Submission Checklist
Project sources identified in the supplied project description: SpaceX REST API v4; Wikipedia Falcon 9 launch tables; IBM Applied Data Science Capstone course materials; and documentation for Pandas, Requests, BeautifulSoup, Matplotlib, Seaborn, Folium, Plotly Dash, and scikit-learn.

Before submission:
- Confirm all seven notebooks are present and saved with outputs.
- Confirm required CSV files are included or have clear download instructions.
- Verify every numerical finding against notebook output.
- Add dashboard screenshots if required by the peer-review rubric.
- Test the dashboard from a clean environment using `requirements.txt`.

---
**Prepared by Harnoor Singh**
