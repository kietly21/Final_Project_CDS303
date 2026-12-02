## 1. Performing Clustering
### 1.1 Explain which variables or principal components were used for clustering and why.

### 1.2 Explain your choice of clustering algorithm and its parameters.

### 1.3 Justify the number of clusters where applicable.

### 1.4 Evaluate clustering quality using appropriate evaluation metrics (e.g., Silhouette Score).

Visualize the clustering results using appropriate plots.

## 2. Characterize and Interpret Your Clusters
For each cluster, address:

### 2.1 What are its defining characteristics?

### 2.2 How is it different from other clusters?

### 2.3 Are there any unexpected or interesting patterns?

### 2.4 What would be an appropriate, descriptive name for this cluster?

Use appropriate tables and visualizations, such as:

Cluster-level summary statistics

Box plots or distribution plots

Heatmaps of cluster profiles

Spatial visualizations, if applicable

## 3. Apply Classification
Artificial Neural Network (ANN)

Include:

Target variable: Cluster labels generated from your clustering analysis.

Input variables: Original variables and/or relevant supplementary variables that may help explain cluster membership.

Model training: Describe your train-test split, preprocessing, and model settings.

Model evaluation: Report a confusion matrix and appropriate classification metrics, such as accuracy, precision, recall, and F1-score.

## 4. Explain Cluster Membership Using SHAP

### 4A. Global feature importance

#### 4A1. Which variables are most influential across the classification model?

Present and interpret an overall SHAP feature importance visualization.

### 4B. Cluster-specific feature importance

#### 4B1. Which variables are most influential in predicting membership in each cluster?

#### 4B2. How do high or low values of these variables contribute to the prediction of a particular cluster?

#### 4B3. Do different clusters have different sets of influential variables?

Present a SHAP summary plot for each cluster and discuss the results.

### 4C. Comparison with cluster profiles

Compare your SHAP results with the descriptive analysis conducted in Task 2.

Are the results consistent with the observed cluster characteristics?

Did SHAP reveal any patterns that were not obvious from the descriptive statistics?

Are there any variables that are important for distinguishing particular clusters but not others?

## 5. Discuss Your Findings and Their Implications

### 5.1 Key findings: What are the two or three most important findings from your analysis?

### 5.2 Research question: To what extent did your analysis answer your research question?

### 5.3 Practical implications: How could your intended audience use these findings? What specific decisions, comparisons, or further investigations could they inform?

### 5.4 Limitations: What limitations arise from your data, preprocessing decisions, PCA, clustering, classification, or model interpretation?

Future improvements: What additional datasets or analytical approaches could strengthen your findings?
