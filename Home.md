## ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQTaGMv1ulbU-j_F4d4sI-rsnvG8xlmSdi7Rw&s)

Welcome to the Neurohackademy 2024 HCP1200 Emotional States Wiki page! 

### _**Using Machine Learning to Classify Emotional States in the Human Connectome Project - Hackathon Project Overview**_

**1. Objective**:

* To build a machine learning predictive modeling tool that can classify subjects into emotional state groups [output] based on structural & functional neuroimaging data [inputs].

**2. Educational Goals:**

* The goal of this hackathon project is to develop a suite of open-source tools used to make meaning of various neuroimaging modalities. 

* _Deploy open-source analysis pipelines in Python across various imaging modalities_
* _Applying traditional machine learning classification models_

**3. Dataset:**

Human Connectome Project (HCP) S1200 Dataset

**4. Data Modalities:**

* **Structural Data:**

* Pre-processed FreeSurfer volume and cortical thickness ROI measurements
* Pre-processed structural connectivity measurements (if accessible)
* Pre-processed diffusion measurements (if accessible)

* **Functional Data (future supplementary data to aid in ML model performance):**

_**Future Directions to examine brain ROI activation trends (correlations) between resting-state and task-based fMRI data for the emotional processing task:**_
* Working Memory
* Gambling
* Motor
* Language
* Social Cognition
* Relational Processing
* Emotional Processing

**5. Behavioral Data:**

_**Use the following behavioral assessments to establish classification group ground truths:**_
* Penn Emotion Recognition Test
* NIH Toolbox Emotion Battery (NIHTB-EB) to examine 4 domains (17 sub-domains) of emotion:

1. Psychological Well Being
2. Negative Affect
3. Social Relationships
4. Stress and Self-Efficacy
5. Factor Five Model of Personality (if the scores of this survey are important predictors of emotional state)

**6. Data Format:**

- Each subject is a row
- For each subject, their group label is the clustering analysis categorization
- Each feature/predictor is a column
- Single features should be summarized at the subject level

**7. Machine Learning Predictive Framework:**

_**Iterations:**_
- Phase I: Develop a logistic regression classification model to ingest structural data measurements (FreeSurfer volume and cortical thickness measurements)
- Phase II: Refine model and framework or test other models

If more data is ready for ingestion, retrain with additional data

**8. Components of predictive framework:**
* Feature Importance/Sensitivity Analysis
* ML Model Predictive Performance
* Explainability Metrics
* Data Visualization


