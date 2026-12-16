# Crime Analytics in Washington, D.C.
**Final Project**

**Team:** Myles Lewis, Kiet Ly · CDS 303 Data Mining

## Introduction

As part of Final Project 2 we identified that bar and nightclub license density is only weakly associated with the proportion of late night crime (correlation coefficient r=0.17), and that Metro entrance density loads on a different principal component from the timing of crime. Here we examine if there are 'nightlife' type census tracts – places where late night crime is concentrated – and where bars, night clubs and Metro entrances are numerous. We also compare such areas with those where crime predominantly occurs during the day and/or early evening.

To address our research question we:

1. **Clustered (Section 1)** 174 census tracts according to eight (crime-related) variables, using the k-means clustering method. Principal component analysis was used to reduce these to just 3 variables (components) accounting for 62.9% of variation – resulting in identification of 4 clusters.
2. **Characterized (Section 2)** the clusters. Using non-clustering variables (alcohol licenses, Metro entrances and American Community Survey (ACS) data on residents), we labeled and analyzed the four clusters.
3. **Developed a classifier (Section 3)** – a Random Forest – to predict which cluster a census tract belongs to based solely on the non-crime variables. This investigates whether non-crime variables can be used to recognize different types of crime patterns.
4. **Used Explainable AI (Section 4)** – specifically SHapley Additive exPlanations (SHAP) – to determine which non-crime variables most encourage (or discourage) prediction of each cluster.
5. **Presented our results (Section 5)** and reflected on their significance for the Mayor's Office of Nightlife and Culture (MONC) and Advisory Neighborhood Commission (ANC) (our target audience – as for Project 2).

Four clusters were identified – High-density (theft focused – 76 tracts); Late-night/weekend (25 tracts); Violent-mix (42 tracts); and Vehicle-theft (lower density – 31 tracts). While there is a late night/weekend cluster, it is not straightforwardly a 'nightlife' cluster – only 12 of the 25 tracts in this cluster have 5+ bar licenses. Furthermore, the Random Forest was unable to consistently distinguish between this cluster and the High-density cluster. Rather than associating violent crime with entertainment facilities, we find that violent crime relates to levels of poverty and income.

## 1. Performing Clustering

Code can be found in [Myles_Kiet_Full_Project_Pipeline.ipynb](code/Myles_Kiet_Full_Project_Pipeline.ipynb), Part 3. Figures are in `figures/`. Tables are created in an `outputs/` folder when the notebook is run.

### 1.1 Explain which variables or principal components were used for clustering and why.

**Variables (8, crime only).** Alcohol license, Metro and American Community Survey (ACS) variables were not used to form clusters. They were held back to describe the clusters and to act as predictors in the classification step, so that explaining the clusters does not reuse the variables that created them.

| Group | Variable | Transformation |
|---|---|---|
| Timing | Evening share (15:00 - 22:59) | none |
| Timing | Midnight share (23:00 - 6:59) | none |
| Timing | Weekend share | none |
| Offense mix | Violent share | log(1+x) |
| Offense mix | Burglary share | log(1+x) |
| Offense mix | Motor-vehicle theft share | none |
| Offense mix | Theft-from-vehicle share | none |
| Intensity | Incidents per km² | log(1+x) |

- **Tracts.** Tracts needed at least 30 well-timed incidents. This leaves 174 of 206 tracts (32 excluded). There are no missing values in these variables.
- **Left out.** Daytime share (the three time shares sum to 1), other-theft share (offense shares sum to 1) and gun share (r = 0.87 with violent share, so including both would count violence twice).
- **Density.** Incidents are per km² rather than per resident, because downtown tracts have few residents.
- **Standardization.** All variables were converted to z-scores (mean 0, standard deviation 1), so PCA (principal component analysis) is based on the correlation matrix and no variable dominates through its scale.

**Principal components.** PCA removes the correlation between inputs, so k-means does not count overlapping variables twice, and it drops low-variance directions that are mostly noise. Three components were retained (62.9% of variance). Parallel analysis (eigenvalue larger than the 95th percentile of shuffled data) and the Kaiser rule (eigenvalue > 1) agree: PC1-PC3 pass both and PC4 passes neither.

| Component | Eigenvalue | % variance | % cumulative | Random data 95th percentile |
|---|---|---|---|---|
| PC1 | 1.95 | 24.4 | 24.4 | 1.44 |
| PC2 | 1.71 | 21.4 | 45.8 | 1.28 |
| PC3 | 1.36 | 17.1 | 62.9 | 1.17 |
| PC4 | 0.82 | 10.3 | 73.2 | 1.09 |

- **PC1.** Violent share (+0.81), burglary share (+0.66) and theft-from-vehicle share (-0.56).
- **PC2.** Incidents per km² (+0.79) against motor-vehicle theft share (-0.64).
- **PC3.** Midnight share (+0.73) against evening share (-0.70). This is the midnight-versus-evening contrast that is central to our research question.

![Scree and cumulative variance](figures/cluster_scree_cumulative.png)

*Scree plot and cumulative variance*

![Component loadings](figures/cluster_loadings_heatmap.png)

*Component loadings*

### 1.2 Explain your choice of clustering algorithm and its parameters.

K-means (Euclidean distance) was applied to the 3 PC scores. PCs are standardized, uncorrelated, continuous variables, so Euclidean distance is meaningful for them, and k-means gives one hard cluster per tract that can be used as the target in classification.

- `n_init = 50` random restarts. The run with the lowest within-cluster sum of squares (inertia) is kept.
- Fixed random seed, so results are reproducible.
- k was compared from 2 to 8 (see 1.3).
- The same clustering was repeated on 2 PCs, 4 PCs and on all 8 standardized variables without PCA, to test how much the result depends on these choices.

### 1.3 Justify the number of clusters where applicable.

k = 4 on 3 PCs was chosen. No single metric decides this, but together they point to 4:

| k | Silhouette | Calinski-Harabasz | Davies-Bouldin | Inertia | Stability (mean ARI) |
|---|---|---|---|---|---|
| 2 | 0.267 | 59.5 | 1.44 | 646.6 | 0.66 |
| 3 | 0.304 | 67.7 | 1.15 | 485.7 | 0.85 |
| **4** | **0.332** | **75.4** | **1.005** | **373.2** | **0.92** |
| 5 | 0.278 | 69.8 | 1.16 | 328.1 | 0.64 |
| 6 | 0.279 | 67.7 | 1.11 | 288.7 | 0.60 |
| 7 | 0.277 | 67.9 | 1.02 | 252.9 | 0.70 |
| 8 | 0.278 | 64.7 | 0.92 | 233.5 | 0.66 |

- **Silhouette and Calinski-Harabasz** are both highest at k = 4. Davies-Bouldin is lowest at k = 4 among k = 2-7 (k = 8 is lower only because it has a one-tract cluster).
- **Elbow.** Inertia falls by 113 from k = 3 to 4, but only by 45 from k = 4 to 5. This is a mild elbow at k = 4.
- **Stability.** Stability was measured as the adjusted Rand index (ARI) between the full-data clustering and clusterings of random 80% subsamples. It is 0.92 at k = 4 and drops to 0.64 at k = 5.
- **Cluster size.** The smallest k = 4 cluster has 25 tracts, enough to describe and classify. k = 8 produces a cluster with one tract.
- **Interpretability.** At k = 4 the clusters have clearly different crime profiles. With k = 3 two of those profiles are merged, and with k = 5 clusters become hard to tell apart.

**What ARI measures.** The adjusted Rand index (ARI) measures how closely two clusterings of the same tracts agree, after correcting for the agreement expected by chance. A value of 1 means the two clusterings are identical, 0 means agreement no better than random labeling, and negative values mean worse than chance. Here, stability is the ARI between the clustering of all tracts and the clustering of a random 80% subsample (200 repeats, compared on the sampled tracts only), so a high value means the clusters do not depend on which tracts are included. The robustness table in 1.4 uses ARI in the same way, to compare the 2-PC, 4-PC and no-PCA clusterings with the main solution.

2 PCs give higher silhouette values (0.40 at k = 3), but silhouette is not comparable across different numbers of dimensions. Those 2 PCs also leave out PC3 (midnight versus evening), so the number of PCs was chosen by parallel analysis and interpretability, and k within it.

![k selection metrics](figures/cluster_k_selection.png)

*Cluster quality metrics by k*

### 1.4 Evaluate clustering quality using appropriate evaluation metrics (e.g., Silhouette Score).

| Metric (k = 4, 3 PCs) | Value |
|---|---|
| Silhouette score | 0.332 |
| Calinski-Harabasz index | 75.4 |
| Davies-Bouldin index | 1.005 |
| Bootstrap stability (ARI) | 0.92 |

Mean silhouette by cluster:

| Cluster | Tracts | Mean silhouette |
|---|---|---|
| High-density, theft-dominated | 76 | 0.33 |
| Late-night and weekend | 25 | 0.24 |
| Violent-mix | 42 | 0.46 |
| Vehicle-theft, lower density | 31 | 0.24 |

**Robustness.** Agreement with the main solution (3 PCs):

| Clustering input | ARI vs main | Tracts in a different cluster (%) |
|---|---|---|
| 2 PCs | 0.44 | 34.5 |
| 4 PCs | 0.93 | 2.9 |
| All 8 z-scored variables (no PCA) | 0.84 | 5.7 |

**Interpretation.**
- A silhouette of 0.33 is weak-to-moderate separation. The clusters overlap and tracts lie on a continuum, so the clusters are useful summaries, not natural categories. Four tracts have a negative silhouette (76.03, 78.06, 87.01, 95.08) and sit between clusters.
- Violent-mix is the most clearly separated cluster (0.46). Late-night and weekend, and Vehicle-theft, lower density, are the least (0.24).
- The solution is stable (ARI 0.92) and almost the same with 3 or 4 PCs (2.9% of tracts move). It is similar without PCA (5.7%), so PCA does not drive the findings. Using 2 PCs changes the result substantially (34.5% of tracts move), because PC3 carries the midnight-versus-evening contrast that defines the late-night cluster.

### Visualization of the clusters

![Clusters in principal component space](figures/cluster_pc_scatter.png)

*Tracts in PC space, colored by cluster*

![Silhouette and cluster sizes](figures/cluster_silhouette_sizes.png)

*Silhouette by tract and cluster sizes*

Cluster profiles are shown in Figure 2 (heat map) in Section 2, and the map of tracts is Figure 4.

## 2. Characterize and Interpret Your Clusters

### 2.1 What are its defining characteristics?

Table 1. Cluster sizes and shares of the city
| Cluster | Tracts | % of tracts | % of population | % of all incidents | % of violent incidents | % of gun incidents | incidents per 1000 residents |
|---|---|---|---|---|---|---|---|
| High-density, theft-dominated | 76 | 43.7 | 45.2 | 53.5 | 40.0 | 33.9 | 46.1 |
| Late-night and weekend | 25 | 14.4 | 12.4 | 17.7 | 15.0 | 15.7 | 55.8 |
| Violent-mix | 42 | 24.1 | 24.5 | 17.0 | 35.8 | 40.7 | 27.0 |
| Vehicle-theft, lower density | 31 | 17.8 | 17.9 | 11.8 | 9.2 | 9.8 | 25.5 |

#### High-Density, Theft-Dominated (76 tracts)
The key defining characteristics are that it has the highest crime density, with a median of 359 incidents per km^2. Remaining theft accounts for the largest amount of incidents (54.2%), accompanied by theft related to vehicles. Violent crime (8%) and gun-related crime (3.7%) occupy relatively small proportions. Crime is most condensed during the evening, with 45.5% of incidents happening between 3:00 PM and 10:59 PM. These zones also have the highest population density and median household income of about $135,000, accompanied by the lowest poverty rate (8.7%). 

#### Late-Night and Weekend (25 tracts)
This cluster is primarily defined by the timing of its crime. Roughly, 30.9% of incidents happen from 11:00 PM to 6:59 AM, while 32.3% occur on weekends. Both are the highest shares among the four clusters. These areas also have the highest density of alcohol licenses, bars, and dancing licenses. Approximately 80% of the tracts contain at least one bar or nightclub license. Its crime density is also high, with a median of roughly 353 incidents per km^2.

#### Violent-Mix (42 tracts)
The violent-mix cluster has the highest violent-related crime share of 20.9% and a gun-crime share of 13%. It also has higher ratios of assault with a deadly weapon (9.8%), robbery (8.8%), and burglary (6.2%) than other clusters. Its crime concentration is about 150 incidents per km^2. These zones also have the lowest median household income ($53,000), highest poverty rate (30.5%), and highest tenant occupants (67.9%). Most of these tracts (83%) are found in wards 7 & 8.

#### Vehicle-Theft, Lower Density (31 tracts)
This cluster has the lowest crime density, with a median of about 88 incidents per km^2. But, vehicle-relevant theft accounts for a substantial proportion of its incidents: automobile theft makes up for 29.2%, and theft from vehicles accounts for 33.3%. Collectively, these classifications portray roughly 58.5% of incidents in the regular tract (combined, the median tract has about 58.5%; the medians of the two parts do not sum to this). These areas also have the lowest population concentration and renter share, with a median renter share of about 33%.

### Figure 2. Heat Map

![Cluster profile heat map](figures/cluster_profile_heatmap.png)

### 2.2 How is it different from other clusters?

#### High-Density, Theft-Dominated
Compared to Late-Night and Weekend cluster, this aggregation has a similar total crime concentration but a lower midnight crime share (15.2% vs. 30.9%) and a higher evening share (45.5% vs. 33.1%). Additionally, it has a significantly higher crime density than the Violent-Mix and Vehicle-Theft clusters. In contrast to the Violent-Mix cluster, its crime is mainly theft-related rather than violent. Compared with the Vehicle-Theft cluster, it has a higher ratio of other theft (54% vs. 29%) and a higher renter share (61% vs. 33%).

#### Late-Night and Weekend
Different from the High-Density and Theft-Dominated cluster, this cluster has a very high density of incidents during midnight hours and weekends. It also has more bar and nightclub licenses per km^2. Unlike with the Violent-Mix cluster, it has less violent incidents and significantly more nightlife establishments. Compared with the Vehicle-Theft group, it has about four times the crime density and a higher midnight crime portion (30.9% vs 14.3%).

#### Violent-Mix
This cluster varies most through its high violent-related crime and gun-crime shares. In contrast to the Vehicle-Theft cluster, both groups have moderately less nightlife establishments; however, the Violent-Mix cluster has a higher violent-crime portion (20.9% vs 8.3%) and lower median income ($53,000 vs $120,000). This has a lower crime concentration than the High-Density and Late-Night groups, but a higher proportion of violent incidents.

#### Vehicle-Theft, Lower Density 
When we compare this cluster with the Violent-Mix cluster, this group has a lower violent-crime share (8.3% vs. 20.9%) and higher median income ($120,000 vs $53,000). Contrary to the High-Density and Late-Night clusters, it has roughly 1/4 of their crime density and fewer alcohol-licensed businesses. Its primary difference is the higher ratio of vehicle-related theft.

| Variable | Late-night and weekend - median | High-density, theft-dominated - median | p-value |
|---|---|---|---|
|Midnight share (23:00 - 6:59) | 30.9% | 15.2% | <0.001 |
| Violent Share | 8.8% | 8% | 0.415 |
| Incidents per km^2 | 353.1 | 359.1 | 0.940 |
| All alcohol licenses per km^2 | 31.3 | 26.9 | 0.680 |
| Bar & nightclub licenses per km^2 | 10.8 | 4.6 | 0.128 |
| Dancing licenses per km^2 | 4.5 | 1.5 | 0.055 |

### Figure 3. Late-night and weekend versus the other clusters

![Crime variables by cluster](figures/cluster_boxplots_crime.png)

![Variables not used for clustering, by cluster](figures/cluster_boxplots_context.png)

### 2.3 Are there any unexpected or interesting patterns?

Figure 4. DC census tracts by cluster.

![Washington, D.C. census tracts by crime-pattern cluster](figures/cluster_map.png)

#### High-Density, Theft-Dominated
Something interesting that was discovered is that this cluster has a moderately low violent-crime share however represents for roughly 40% of all violent altercations throughout the dataset. This is due to it comprising of the biggest number of tracts and incidents.

Figure 5a. High-density, theft-dominated tracts

![High-density, theft-dominated tracts](figures/cluster_high_density_map.png)

#### Late-Night and Weekend
An interesting discovery is that late-night crime does not automatically suggest more violent crimes. Its violent-crime share is only 8.8%, which is alike to the High-Density and Theft-Dominate group. Another interesting pattern is that not all tracts in this cluster have lots of bars or nightclubs. For instance, various tracts in Ward 7 contain high midnight crime shares regardless of having few nightlife establishments. This implies that nightlife venues cannot explain late-night crime patterns across all these areas. This cluster has a somewhat low mean silhouette score of 0.24, meaning that some tracts do not match the cluster as much as others.

| Bar Licenses per tract | Tracts | Median Midnight Share | Median Violent Share | Median Income | Wards |
|---|---|---|---|---|---|
|5 or more | 12 | 30.2% |7.2% | $114,000 | 2(6), 1(3), 6(2), 5(1) |
|3 - 4 | 3 | 38.3% | 7.7% | $114,000 | 2, 4, 6 |
|0 - 2 | 10 | 31.6% | 11.2% | $83,000 | 7(5), 2(2), 5, 6, 8 |

#### Violent-Mix
The most unexpected pattern is that the cluster with the greatest violent and gun crime contains the fewest businesses, so violent crime here does not follow nightlife. This argues the assumption that areas with more nightlife activity have more violent crimes. It also accounts for roughly 36% of all violent incidents and 41% of gun-related occurrences, even though it contains only 24.5% of the population. 83% of its tracts are within wards 7 & 8. Its silhouette score is 0.46, which is a high mean, making it the most clearly separated group. 

#### Vehicle-Theft, Lower Density
Based on the results, vehicle theft is most predominant in the quietest residential areas, where there are the most owner-occupied tracts. This may suggest that parked vehicles are the primary thing to steal. The cluster is condensed in Wards 4 and 5, which contain 21 of its 31 tracts (68%), including 57% of Ward 4's tracts, with six more in Ward 7.

### 2.4 What would be an appropriate, descriptive name for this cluster?

#### High-Density, Theft-Dominated
This title records the two features that identify the cluster apart: the highest crime per sq kilometer, and a crime combination that is mainly theft other than vehicle theft. 

#### Late-Night and Weekend
This name "Late-Night and Weekend" explains the timing that defines the cluster. We did not call it "nightlife" cluster, due to only 12 of 25 tracts having five or more bar licenses and ten have two or less, so late-night crime is not always connected to establishments.

#### Violent-Mix
Violent-Mix reports the combination of offenses, a high amount of violent and gun crime. It does not indicate the most violent crime in total or the most crime overall, given that the cluster has fewer crime per square kilometer than the high-density and late-night clusters.

#### Vehicle-Theft, Lower Density 
This cluster name records the type of theft (roughly 58% of incidents are vehicle thefts) and the lowest crime density of any cluster. 

## 3. Classification (Random Forest)

Code can be found in [Myles_Kiet_Full_Project_Pipeline.ipynb](code/Myles_Kiet_Full_Project_Pipeline.ipynb), Part 5. Figures are in `figures/`. Tables are created in an `outputs/` folder when the notebook is run.

**Model.** Random Forest (RF) was chosen as it can handle a relatively small dataset (173 tracts), non-Normal and correlated data and there is no requirement to standardize. It also provides variable importance. Neural networks require a larger dataset and are less easily interpreted, so RF was selected for this analysis.

**Target.** The 4 cluster names identified in Task 1.

**Inputs (15 – none were used to generate clusters).**

- Number of alcohol, bar/nightclub, restaurant, retail (off-premises), entertainment, dance and cover charge licenses/km².
- Number of metro entries and stations/km².
- American Community Survey (ACS) data relating to residents including: population density; median household income; median age; poverty rate; percentage renting; and percentage travelling by public transport.

Cluster names, IDs (GEOID, NAME and TRACT) and all crime data (proportions, numbers and rates per km² and/or 1000 residents) were not used as inputs. These were used to generate clusters. However, tract 9800 (17 people, National Mall) is excluded as ACS data for this tract is poor. There are therefore 173 tracts.

### Training

- Train/test split (stratified): train (75%, 129 tracts); test (25%, 44 tracts). random_state = 42.
- Missing data (income for 7 tracts; percentage renting for 1 tract) was imputed using the median value from the training data. Tree models do not require data to be standardized.
- Number of trees: 500. min_samples_leaf = 2. max_features = 'sqrt'. class_weight = 'balanced'. Model hyperparameters were not extensively optimized as, given the relatively small number of tracts (173), optimization tended to optimize for random error.
- As the test set is also small, repeated (3 times) stratified 5-fold cross-validation is additionally undertaken to assess performance.

### Results

| | Accuracy | Balanced accuracy | Macro F1 | Majority class baseline |
|---|---|---|---|---|
| Test set (44 tracts) | 0.659 | 0.531 | 0.500 | 0.432 |
| Repeated 5-fold cross-validation (mean, sd) | 0.642 (0.062) | 0.563 (0.070) | 0.548 (0.076) | 0.439 |

Cluster-level results from one cross-validated pass (accuracy 0.630) for all 173 tracts:

| Cluster | Precision | Recall | F1 | Number of tracts |
|---|---|---|---|---|
| High density, high theft | 0.69 | 0.75 | 0.72 | 76 |
| Late night/weekend | 0.40 | 0.16 | 0.23 | 25 |
| Violent mix | 0.66 | 0.74 | 0.70 | 42 |
| Low density, vehicle theft | 0.52 | 0.57 | 0.54 | 30 |

Vehicle theft has 30 tracts here and 31 in Task 2, because tract 9800 is excluded from classification.

### Evaluation metrics and baseline

**Why recall.** Accuracy alone hides how the model does on each cluster, and the clusters are unequal in size (25 to 76 tracts). A model can reach a reasonable accuracy by predicting the large clusters well and missing a small one. Recall answers the question that matters here: of the tracts that truly belong to a cluster, what proportion does the model find? It shows directly that Late-night and weekend tracts are mostly missed (recall 0.16), while High-density and Violent-mix tracts are found (0.75 and 0.74). Recall is reported alongside precision and F1. Balanced accuracy (the mean recall across clusters) and macro F1 (the unweighted mean F1 across clusters) are also used, so that small clusters count as much as large ones. Macro F1 is also the score used for permutation importance.

**Baseline accuracy.** The baseline is the majority-class rule: always predict the largest cluster, High-density, theft-dominated, for every tract. Its accuracy is the share of tracts in that cluster. In the test set this is 19 of 44 tracts = 0.432 (about 43%). Across all 173 tracts it is 76 of 173 = 0.439 (about 44%), which is the baseline for cross-validation. For balanced accuracy the baseline is 0.25 (1 in 4).

**What the baseline implies.** The model has to beat it to show that it has learned something beyond the cluster sizes. It does: test accuracy (0.659) and cross-validated accuracy (0.642) are about 20 to 23 percentage points higher, and balanced accuracy (0.53 and 0.56) is more than double 0.25. However, the baseline never predicts the other three clusters, so the margin is moderate, and the low recall for Late-night and weekend (0.16) shows that this cluster is still mostly missed.

![Test set confusion matrix](figures/fig5_confusion_test.png)

*Test set confusion matrix*

![Cross-validated confusion matrix](figures/fig6_confusion_cv.png)

*Cross-validated confusion matrix*

### Important variables

Permutation importance relates to the decrease in macro F1 score that occurs when a variable is randomly permuted (assessed using out-of-fold data):

| Variable type | Decrease in macro F1 (sd) |
|---|---|
| Alcohol licenses (7 variables) | 0.188 (0.067) |
| ACS resident data (6 variables) | 0.143 (0.060) |
| Metro (2 variables) | 0.048 (0.041) |

Of these, poverty rate is most important (0.069). However, individual alcohol license variables are not highly important as they are highly inter-related.

![Permutation importance](figures/fig7_permutation_importance.png)

*Permutation importance*

### Interpretation

Violent mix tracts have the highest levels of poverty (30.5%) compared to 8.7-14.4% for other tracts. They also have almost no bars/nightclubs (median 0 licenses). Vehicle theft tracts similarly have minimal venues. By contrast, high density and late night tracts have high numbers of bars/nightclubs (4.6 and 10.8 licenses/km² respectively).

The model reasonably well identifies the High-density, Violent-mix and Vehicle-theft clusters (recall 0.57-0.75).

The late night cluster is difficult to differentiate. Within this cluster of 25 tracts, 14 are predicted to be high density. These are comparable to high density tracts in terms of crime density, venues and residents. What differentiates late night tracts is the time at which crimes occur. None of the input variables captures this. Therefore it is appropriate not to refer to this as a nightlife cluster.

### Notes

- Accuracy does not confirm that clusters represent useful or transferable information. The cluster analysis silhouette score was 0.33 and there is overlap between clusters.
- For 173 tracts, there is some variability between fold results (sd 0.06-0.08). Furthermore, the test set of 44 tracts is also quite noisy. Single variable importances fall within this inter-fold variability, other than for poverty rate and the variable types.
- Inter-related alcohol license variables are similarly important. However, this reflects rather than causes the identified crime trends.


## 4. Explain Cluster Membership Using SHAP

Code can be found in [Myles_Kiet_Full_Project_Pipeline.ipynb](code/Myles_Kiet_Full_Project_Pipeline.ipynb), Part 6.

SHAP was applied to the Random Forest model to comprehend how neighborhood characteristics participate in predicting association in the four crime clusters. The analysis utilized 15 non-crime predictors and the test set of 44 census tracts. Positive SHAP values drive a prediction toward a cluster, whereas negative values push it away. The results explain the model's predictions, not cause-and-effect relationships.

### 4A. Global feature importance

#### 4A. Which variables are most influential across the classification model?
![Global SHAP Feature Importance (test set, n = 44)](figures/fig1_global_SHAP.png)

The global SHAP results demonstrate that the poverty rate was the most impactful variable, with a mean absolute SHAP value of 0.04995. Various important variables included median household income (0.03486), renter share (0.03006), bar/nightclub licenses (0.03070), and alcohol licenses (0.03999). In contrast, Metro entrances (0.00560) and stations (0.00381) had the lowest significance. The graph above displays the 10 most important variables. 

These results imply that the model counted more on social/economic traits and alcohol-related business density than on Metro admission to identify the different clusters association. Though global importance does not indicate if a variable increases or reduces the chances of a specific cluster. 

### 4B. Cluster-specific feature importance

### High-density, theft-dominated

![SHAP Summary: High-Density, theft-dominated(held-out test set, n=44)](figures/fig2_SHAP_summary.png)

The most prominent variables were all alcohol licenses (0.06328), restaurant licenses (0.04454), poverty rate (0.03019), and entertainment licenses (0.03015). Larger alcohol-license, restaurant, and entertainment densities normally drove predictions toward this cluster. Additionally, increased population density and renter share participated positively. While, increased poverty rates pushed predictions away from this cluster. This indicates that the model related this cluster with areas having higher business operation and population, rather than areas with higher poverty rates.

### Late-night and Weekend
![SHAP Summary: Late-night and Weekend, held-out test set (n = 44)](figures/fig3_latenight_weekend.png)

The most significant variables were bar/nightclub licenses (0.05098), dancing licenses (0.04195), and entertainment licenses (0.02760). Increased dancing and entertainment license densities typically assisted in predicting this cluster. High bar/nightclub license density pushed predictions strongly toward this cluster, and low density pushed them away. This demonstrates that nightlife-related businesses were essential for determining this cluster.  

### Vehicle-theft, lower density
![SHAP Summary: Vehicle-theft, lower density, held-out test set (n = 44)](figures/fig4_vehicle_theft_lower.png)

Poverty rate (0.06616), renter share (0.04625), all alcohol licenses (0.04177), and median household income (0.03976) were the most impactful variables. Higher poverty, renter share, population density, and alcohol-license density regularly drove predictions away from this cluster. Higher household income is usually positively associated with predicting membership. These results imply that the model is related to this cluster with less business activity, lower population, and lower poverty. These traits are consistent with its lower-density profile. 

### Violent-mix
![ SHAP Summary: Violent-mix held-out test set (n = 44)](figures/fig5_violent_mix.png)

Poverty rate (0.08689) is the most significant variable, followed by median household income (0.06513), all alcohol licenses (0.03819), and entertainment licenses (0.03544). Increased poverty rates and reduced household income heavily contributed to predicting this cluster. Lower alcohol-license and entertainment-license densities also drove predictions. This means that the model identified the violent-mix cluster primarily through social and economic traits, specifically through higher poverty and lower household income.

#### Differences between clusters

Generally, the SHAP results displayed the various important variables for each cluster. Alcohol-related business density was specifically impactful for the high-density, theft-dominated, and late-night and weekend clusters. In comparison, the poverty rate and household income were important for the violent-mix and vehicle-theft, lower-density clusters.

While analyzing the results, the poverty rate was found to be especially useful for differentiating the last two clusters, however its direction varies: increased poverty contributed to violent-mix and away from vehicle-theft, lower density. This shows that the same variables can assist differently depending on a specific cluster the model is predicting.

### 4C. Comparison with cluster profiles

#### High-density, theft-dominated
This cluster's high crime density and theft-intense profile were supported by SHAP results displaying the significance of alcohol licenses, restaurant activity, and population density. 

#### Late-night and weekend
Increased midnight and weekend crime shares were consistent with the essential bar/nightclub, dancing, and entertainment license. But the model does not directly distinguish late-night crime since crime timing was not a predictor.

#### Violent-mix
The high violent-crime share (20.9%), gun-crime share (13%), and poverty rate were consistent with SHAP being determined as its strongest predictor and household income as its second.

#### Vehicle-theft, lower-density
The low overall crime density and increased vehicle-related theft shares are supported by SHAP results displaying that reduced population density and lower business density contributed toward predicting this cluster.

## 5. Discuss Your Findings and Their Implications

### 5.1 Key findings

1. **Four different types of crime.** Using k-means (with k=4 and 3 components) we divided 174 tracts into four groups – High-density (theft focused) (76 tracts); Violent-mix (42 tracts); Vehicle-theft (lower density) (31 tracts); and Late-night and weekend (25 tracts). While clusters remained consistent (adjusted Rand index 0.92), the silhouette score was weak-to-moderate (0.33) meaning that there is some overlap between clusters.
2. **Late-night crime is not solely associated with nightlife.** While the Late-night and weekend cluster has the largest proportion of crime occurring at both midnight (30.9%) and during weekends (32.3%), only 12 (of 25) tracts in this group have 5+ bar licenses. Indeed, 10 tracts have 2 or less bar licenses. The Random Forest (RF) could not reliably distinguish between this group and High-density group (cross-validated recall = 0.16; 14/25 tracts were classified as High-density).
3. **Violent crime relates to socio-economic factors rather than nightlife.** Violent-mix group comprises 24.5% of the population but accounts for around 36% of violent crimes and 41% of gun crimes. It also has the highest level of poverty (30.5%) and lowest income ($53,000) – and virtually no bars (median = 0). 35/42 tracts in this group are in Wards 7 and 8. Again, poverty rate and income were key drivers (highest SHapley Additive exPlanations (SHAP) values) for this group.
4. **Classification and SHAP analysis confirmed the above groupings.** Using non-crime data, RF outperformed a baseline model which always allocated tracts to the most common group (cross-validated accuracy 0.642 vs 0.439). Alcohol license density was predominantly used to identify the High-density and Late-night groups. Poverty and income were used to recognize Violent-mix and Vehicle-theft groups.

### 5.2 Research question

Do 'nightlife-type' areas exist – areas where late-night crime concentrates – which also have numerous night-time facilities (bars, night-clubs etc.) and Metro stations? And how do such areas differ from those where daytime crime predominates?

Our analysis shows:

- **Yes** – there is a group of 25 tracts (14.4%) which have around double the midnight crime proportion of the High-density group (30.9% vs 15.2%). This group also has greater numbers of bars and dance facilities than other groups.
- **No** – this is not a distinct nightlife group. As noted earlier, late-night crime also occurs in areas with limited night-time facilities (such as Ward 7). Furthermore, principal component analysis (PCA) undertaken in Project 2 indicated that midnight crime proportion was only weakly related to bar density (r=0.17). Metro variables were not highly important in either RF or SHAP analysis.

Generally, differences between 'nightlife-type' areas and daytime-focused areas relate to times of crime and number of facilities. While the High-density group has comparable levels of crime, it is evening-focused. Another group of tracts has concentrated violent crime – characterized by high levels of poverty and low numbers of facilities. Again, venue regulation is unlikely to help to address this issue.

### 5.3 Practical implications

- **Advisory Neighborhood Commissions (ANCs)** can use our analysis to compare a tract's late-night and violent crime proportions together with the number of facilities to identify similar tracts. When assessing (re)application for licenses, supporting evidence should be obtained to assess whether specific aspects relating to night-time facilities (for example opening hours and security provision) are appropriate for a given area – since late-night crime does not automatically imply that facilities are responsible for it.
- **Mayor's Office of Nightlife and Culture (MONC)** can distinguish between areas where late-night crime occurs in areas with many facilities (and which may be suitable for engaging with stakeholders – including facility owners, local people and agencies) and areas where late-night crime occurs in areas with limited facilities (where other issues are more likely to be relevant).
- **Agencies tackling violent crime** might target the Violent-mix group of tracts – where both violent and gun crime is concentrated and where poverty levels are greatest. As noted above, venue regulation is unlikely to help to tackle this issue.
- **Further work.** The 14 Late-night tracts that were assigned to the High-density group, together with Late-night tracts that have limited facilities, are most helpful for further local analysis.

### 5.4 Limitations

- **Data.** Only one year (2025) of crime data was analyzed – and only reported crime is included. Other data (American Community Survey (ACS) – 2020-2024; licenses – 2026; Metro – 2016) relate to different time periods. Locations were generalized to the block level. For some crimes, times were not available or were not provided promptly. Therefore, only crimes reported within 1 day were analyzed.
- **Pre-processing.** Tracts with <30 (well timed) crimes were removed (so results relate to tracts with higher numbers of recorded crimes). Tract 9800 (National Mall) – a small tract (17 people) – was also removed from the groupings. For 7 tracts, income data was not available and was imputed.
- **PCA.** Only 3 principal components (explaining 62.9% of variation) were retained – resulting in some loss of information. Clusters varied when using 2 principal components (adjusted Rand index 0.44) but were consistent with 4 principal components (0.93) and without PCA (0.84). Selection of k=4 also required subjective assessment as the various measures did not indicate a specific optimal value.
- **Classification.** With 173 tracts, the relatively small test set (44 tracts) led to somewhat variable results (test accuracy = 0.659). Hyper-parameters were not optimized. And while clusters were recognized, accuracy does not confirm that these clusters represent meaningful groupings.
- **Model interpretation.** SHAP analysis was performed only on the 44-tract test set. Variables relating to night-time facilities are inter-related – and so care should be taken when interpreting variable importance. Also, SHAP provides information on model predictions – not on underlying reasons for predictions.

### Future improvements

- Analyze multi-year crime data. Then align license, Metro and ACS data with relevant years.
- Introduce additional variables such as night-time facility opening/closing times, type of alcohol license, land use/zoning details, event schedules and data on night-time population (and/or footfall) – which may help to understand why late-night crime occurs in areas with limited night-time facilities.
- Introduce police data (patrolling and requests for police service) to allow for variations in crime reporting.
- Investigate alternative approaches to cluster identification (for example hierarchical clustering, Gaussian mixtures and location restricted clustering) to assess whether clusters are consistently recognized using different approaches.
- Develop models at a more detailed geographical level (for example block-groups) and/or at an incident level. Perform cross-validated SHAP analysis to analyze all tracts.

## AI Disclosure

We used an AI assistant (Claude, by Anthropic) to help with formatting issues and for ideas about which datasets to use.
