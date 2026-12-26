# ITSM Incident Analytics and Priority Prediction Using Machine Learning

## Project Overview

This project focuses on analyzing IT Service Management (ITSM) incident data and applying Machine Learning techniques to predict ticket priorities and improve incident management.

The project uses Python, Data Analysis, and a Random Forest Classifier to analyze historical ITSM tickets, identify important factors affecting ticket priority, and automate priority prediction for new tickets.

## Objectives

- Analyze historical ITSM incident records.
- Predict ticket priorities using Machine Learning.
- Analyze incident trends monthly, quarterly, and annually.
- Identify important features influencing ticket priority.
- Develop an automated ticket-priority prediction pipeline.
- Explore related changes and IT asset categories.

## Dataset

- File: `DATASET_ITSM.csv`
- Total records: 1,000
- Original features: 25
- Date range: February 2012 – September 2013

Important features include:
- Impact
- Urgency
- Priority
- CI Category
- CI Subcategory
- Number of Reassignments
- Related Incidents
- Related Changes
- Open Time
- Resolution Time

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Machine Learning Model

**Algorithm:** Random Forest Classifier

The model predicts the following priority classes:
- P3
- P4
- P5

### Model Performance

| Metric | Result |
|---|---:|
| Accuracy | 98.97% |
| P3 F1-score | 1.00 |
| P4 F1-score | 0.99 |
| P5 F1-score | 0.99 |

### Important Features

The most influential features identified were:
1. Urgency
2. Impact
3. Category
4. CI Subcategory
5. Number of Reassignments

## Incident Analysis

Historical incident volumes were analyzed monthly, quarterly, and annually.

Key observations:
- Total incident records: 779
- 2012 incidents: 20
- 2013 incidents: 759
- September 2013 recorded 520 incidents.

Basic forecasting models were also evaluated. Their performance was limited by the short historical period and the unusual September increase.

## Automated Priority Prediction

A complete Random Forest prediction pipeline was developed using Scikit-learn and saved using Joblib.

The saved pipeline includes:
- Missing-value preprocessing
- Categorical feature encoding
- Random Forest classification
- Priority prediction for new tickets

The saved pipeline was successfully loaded and tested with a new ticket.

## Project Limitations

- No P1 records and only one P2 record were available.
- Department information was not present in the dataset.
- Incident forecasting requires more historical data.
- RFC and asset failure prediction require additional labelled records.

Therefore, high-priority prediction, department tagging, RFC prediction and asset failure prediction require further development.

## Future Enhancements

- Collect more P1 and P2 incident records.
- Integrate department and assignment-group information.
- Improve forecasting using additional historical data.
- Develop RFC prediction models using change-management records.
- Predict asset failures using maintenance and failure history.
- Integrate the model into an ITSM ticketing application.

## Conclusion

This project demonstrates the application of Data Analytics and Machine Learning in IT Service Management. The Random Forest model achieved 98.97% test accuracy for P3, P4 and P5 priority classification. The project also provides historical incident analysis, feature importance evaluation, and an automated ticket-priority prediction pipeline.

**Domain:** Data Analytics | Machine Learning | IT Service Management
