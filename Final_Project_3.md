## 1. Performing Clustering
### 1.1 Explain which variables or principal components were used for clustering and why.

### 1.2 Explain your choice of clustering algorithm and its parameters.

### 1.3 Justify the number of clusters where applicable.

### 1.4 Evaluate clustering quality using appropriate evaluation metrics (e.g., Silhouette Score).

Visualize the clustering results using appropriate plots.

## 2. Characterize and Interpret Your Clusters
For each cluster, address:

### 2.1 What are its defining characteristics?

Table 1. Cluster sizes and shares of the city
| Cluster | Tracts | % of tracts | % of population | % of violent incidents | % of gun incidents | incidents per 1000 residents |
|---|---|---|---|---|---|---|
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
This cluster has the lowest crime density, with a median of about 88 incidents per km^2. But, vehicle-relevant theft accounts for a substantial proportion of its incidents: automobile theft makes up for 29.2%, and theft from vehicles accounts for 33.3%. Collectively, these classifications portray roughly 58.5% of incidents in the regular tract. These areas also have the lowest population concentration and renter share, with a median renter share of about 33%.

### Figure 2. Heat Map

### 2.2 How is it different from other clusters?

#### High-Density, Theft-Dominated
Compared to Late-Night and Weekend cluster, this aggregation has a similar total crime concentration but a lower midnight crime share (15.2% vs. 30.9%) and a higher even share (45.5% vs. 33.1%). Additionally, it has a significantly higher crime density than the Violent-Mix and Vehicle-Theft clusters. In contrast to the Violent-Mix cluster, its crime is mainly theft-related rather than violent. Compared with the Vehicle-Theft cluster, it has a higher ratio of other theft (54% vs. 29%) and a higher renter share (61% vs. 33%).

#### Late-Night and Weekend
Different from the High-Density and Theft-Dominated cluster, this cluster has a very high density of incidents during midnight hours and weekends. It also has more bar and nightclub licenses per km^2. Unlike with the Violent-Mix cluster, it has less violent incidents and significantly more nightlife establishments. Compared with the Vehicle-Theft group, it has about four times the crime density and a higher midnight crime portion (30.9% vs 14.3%).

#### Violent-Mix
This cluster varies most through its high violent-related crime and gun-crime shares. In contrast to the Vehicle-Theft cluster, both groups have moderately less nightlife establishments; however, the Violent-Mix cluster has a higher violent-crime portion (20.9% vs 8.3%) and lower median income ($53,000 vs $120,000). This has a lower crime concentration than the High-Density and Late-Night groups, but a higher proportion of violent incidents.

#### Vehicle-Theft, Lower Density 
When we compare this cluster with the Violent-Mix cluster, this group has a lower violent-crime share (8.3% vs. 20.9%) and higher median income ($120,000 vs $53,000). Contrary to the High-Density and Late-Night clusters, it has roughly 1/4 of their crime density and fewer alcohol-licensed businesses. Its primary difference is the higher ratio of vehicle-related theft.

| Variable | Late-night and weekend - median | High-density, theft-dominated - median | p-value |
|---|---|---|---|
|Midnight share (23:00 AM - 6:59 AM) | 30.9% | 15.2% | <0.001 |
| Violent Share | 8.8% | 8% | 0.415 |
| Incidents per km^2 | 353.1 | 359.1 | 0.940 |
| All alcohol licenses per km^2 | 31.3 | 26.9 | 0.680 |
| Bar & nightclub licenses per km^2 | 10.8 | 4.6 | 0.128 |
| Dancing licenses per km^2 | 4.5 | 1.5 | 0.055 |

### Figure 3

### 2.3 Are there any unexpected or interesting patterns?

Figure 4. DC census tracts by cluster.

#### High-Density, Theft-Dominated
Something interesting that was discovered is that this cluster has a moderately low violent-crime share however represents for roughly 40% of all violent altercations throughout the dataset. This is due to it comprising of the biggest number of tracts and incidents.
Figure 5a. High-density, theft-dominated tracts

#### Late-Night and Weekend
An interesting discovery is that late-night crime does not automatically suggest more violent crimes. Its violent-crime share is only 8.8%, which is alike to the High-Density and Theft-Dominate group. Another interesting pattern is that not all tracts in this cluster have lots of bars or nightclubs. For instance, various tracts in Ward 7 contain high midnight crime shares regardless of having few nightlife establishments. This implies that nightlife venues cannot not explain late-night crime patterns across all these areas. This cluster has a somewhat low mean silhouette score of 0.24, meaning that some tracts do not match the cluster as much as others.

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

Use appropriate tables and visualizations, such as:

Cluster-level summary statistics

Box plots or distribution plots

Heatmaps of cluster profiles

Spatial visualizations, if applicable

## 3. Classification (Random Forest)

Code can be found in [DC_Crime_Classify.ipynb](code/DC_Crime_Classify.ipynb). Figures are in `figures/` and tables are in `outputs/classification/`.

**Model.** Random Forest (RF) was chosen as it can handle a relatively small dataset (173 tracts), non-Normal and correlated data and there is no requirement to standardise. It also provides variable importance. Neural networks require a larger dataset and are less easily interpreted, so RF was selected for this analysis.

**Target.** The 4 cluster names identified in Task 1.

**Inputs (15 – none were used to generate clusters).**

- Number of alcohol, bar/nightclub, restaurant, retail (off-premises), entertainment, dance and cover charge licenses/km².
- Number of metro entries and stations/km².
- American Community Survey (ACS) data relating to residents including: population density; median household income; median age; poverty rate; percentage renting; and percentage travelling by public transport.

Cluster names, IDs (GEOID, NAME and TRACT) and all crime data (proportions, numbers and rates per km² and/or 1000 residents) were not used as inputs. These were used to generate clusters. However, tract 9800 (17 people, National Mall) is excluded as ACS data for this tract is poor. There are therefore 173 tracts.

### Training

- Train/test split (stratified): train (75%, 129 tracts); test (25%, 44 tracts). random_state = 42.
- Missing data ([income for X tracts; percentage renting for Y tracts]) was imputed using the median value from the training data. Tree models do not require data to be standardised.
- Number of trees: 500. min_samples_leaf = 2. max_features = 'sqrt'. class_weight = 'balanced'. Model hyperparameters were not extensively optimised as, given the relatively small number of tracts (173), optimisation tended to optimise for random error.
- As the test set is also small, repeated (3 times) stratified 5-fold cross-validation is additionally undertaken to assess performance.

### Results

| | Accuracy | Balanced accuracy | Macro F1 | Majority class baseline |
|---|---|---|---|---|
| Test set (44 tracts) | 0.659 | 0.531 | 0.500 | 0.432 |
| Repeated 5-fold cross-validation (mean, sd) | [0.xxx (0.xxx)] | [0.xxx (0.xxx)] | [0.xxx (0.xxx)] | 0.439 |

Cluster-level results from cross-validated analysis (for all 173 tracts):

| Cluster | Precision | Recall | F1 | Number of tracts |
|---|---|---|---|---|
| High density, high theft | 0.69 | 0.75 | 0.72 | 76 |
| Late night/weekend | 0.40 | 0.16 | 0.23 | 25 |
| Violent mix | 0.66 | 0.74 | 0.70 | 42 |
| Low density, vehicle theft | 0.52 | 0.57 | 0.54 | 30 |

![Test set confusion matrix](figures/fig5_confusion_test.png)

*Test set confusion matrix*

![Cross-validated confusion matrix](figures/fig6_confusion_cv.png)

*Cross-validated confusion matrix*

### Important variables

Permutation importance relates to the decrease in macro F1 score that occurs when a variable is randomly permuted (assessed using out-of-fold data):

| Variable type | Decrease in macro F1 (sd) |
|---|---|
| Alcohol licenses (7 variables) | [0.xxx (0.xxx)] |
| ACS resident data (6 variables) | [0.xxx (0.xxx)] |
| Metro (2 variables) | [0.xxx (0.xxx)] |

Of these, poverty rate is most important ([0.xxx]). However, individual alcohol license variables are not highly important as they are highly inter-related.

![Permutation importance](figures/fig7_permutation_importance.png)

*Permutation importance*

### Interpretation

Violent mix tracts have the highest levels of poverty (30.5%) compared to 8.7-14.4% for other tracts. They also have almost no bars/nightclubs (median 0 licenses). Vehicle theft tracts similarly have minimal venues. By contrast, high density and late night tracts have high numbers of bars/nightclubs (4.6 and 10.8 licenses/km² respectively).

The model reasonably well distinguishes between violent mix and vehicle theft tracts and the venue rich clusters (recall 0.57-0.75).

The late night cluster is difficult to differentiate. Within this cluster of 25 tracts, 14 are predicted to be high density. These are comparable to high density tracts in terms of crime density, venues and residents. What differentiates late night tracts is the time at which crimes occur. None of the input variables captures this. Therefore it is appropriate not to refer to this as a nightlife cluster.

### Notes

- Accuracy does not confirm that clusters represent useful or transferable information. The cluster analysis silhouette score was 0.33 and there is overlap between clusters.
- For 173 tracts, there is some variability between fold results (sd [~0.0x-0.0x]). Furthermore, the test set of 44 tracts is also quite noisy. Single variable importances fall within this inter-fold variability, other than for poverty rate and the variable types.
- Inter-related alcohol license variables are similarly important. However, this reflects rather than causes the identified crime trends.


## 4. Explain Cluster Membership Using SHAP
SHAP was applied to the Random Forest model to comprehend how neighborhood characteristics participate in predicting association in the four crime clusters. The analysis utilized 15 non-crime predictors and the test set of 44 census tracts. Positive SHAP values drive a prediction toward a cluster, whereas negative values push it away. The results explain the model's predictions, not cause-and-effect relationships.

### 4A. Global feature importance

#### 4A. Which variables are most influential across the classification model?
![Global SHAP Feature Importance (test set, n = 44)](figures/fig1_global_SHAP.png)

The global SHAP results demonstrate that the poverty rate was the most impactful variable, with a mean absolute SHAP value of 0.04995. Various important variables included median household income (0.03486), renter share (0.03006), bar/nightclub licenses (0.03070), and alcohol licenses (0.03999). In contrast, Metro entrances (0.00560) and stations (0.00381) had the lowest significance. The graph above displays the 10 most important variables. 

These results imply that the model counted more on social/economic traits and alcohol-related business density than on Metro admission to identify the different clusters association. Though global importance does not indicate if a variable increases or reduces the chances of a specific cluster. 

### 4B. Cluster-specific feature importance

### High-density, theft-dominated

![SHAP Summary: High-Density, theft-dominated(held-out test set, n=44)](figures/fig2_SHAP_summary.png)

The most prominent variables were all alcohol licenses (0.06328), poverty rate (0.03019), entertainment licenses (0.03015), and restaurant licenses (0.04454). Larger alcohol-license, restaurant, and entertainment densities normally drove predictions toward this cluster. Additionally, increased population density and renter share participated positively. While, increased poverty rates pushed predictions away from this cluster. This indicates that the model related this cluster with areas having higher business operation and population, rather than areas with higher poverty rates.

### Late-night and Weekend
![SHAP Summary: Late-night and Weekend, held-out test set (n = 44)](figures/fig3_latenight_weekend.png)

The most significant variables were bar/nightclub licenses (0.05098), dancing licenses (0.04195), and entertainment licenses (0.02760). Increased dancing and entertainment license densities typically assisted in predicting this cluster. But, bar/nightclub licenses had negative mean SHAP contributions for both high and low values. This demonstrates that nightlife-related businesses were essential for determining this cluster.  

### Vehicle-theft, lower density
![SHAP Summary: Vehicle-theft, lower density, held-out test set (n = 44)](figures/fig4_vehicle_theft_lower.png)

All alcohol licenses (0.04177), renter share (0.04625), poverty rate (0.06616), and median household income (0.03976) were the most impactful variables. Higher poverty, renter share, population density, and alcohol-license density regularly drove predictions away from this cluster. Higher household income is usually positively associated with predicting membership. These results imply that the model is related to this cluster with less business activity, lower population, and lower poverty. These traits are consistent with its lower-density profile. 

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

1. **Four different types of crime.** Using k-means (with k=4 and 3 components) we divided 174 tracts into four groups – High-density (theft focused) (76 tracts); Violent-mix (42 tracts); Vehicle-theft (lower density) (31 tracts); and Late-night and weekend (25 tracts). While clusters remained consistent (adjusted Rand index 0.92), the silhouette score was only fair (0.33) meaning that there is some overlap between clusters.
2. **Late-night crime is not solely associated with nightlife.** Whilst the Late-night and weekend cluster has the largest proportion of crime occurring at both midnight (30.9%) and during weekends (32.3%), only 12 (of 25) tracts in this group have 5+ bar licences. Indeed, 10 tracts have 2 or less bar licences. The Random Forest (RF) could not reliably distinguish between this group and High-density group (cross-validated recall = 0.32; 9/25 tracts were classified as High-density).
3. **Violent crime relates to socio-economic factors rather than nightlife.** Violent-mix group comprises 24.5% of tracts but accounts for around 36% of violent crimes and 41% of gun crimes. It also has the highest level of poverty (30.5%) and lowest income ($53,000) – and virtually no bars (median = 0). 35/42 tracts in this group are in Wards 7 and 8. Again, poverty rate and income were key drivers (highest SHapley Additive exPlanations (SHAP) values) for this group.
4. **Classification and SHAP analysis confirmed the above groupings.** Using non-crime data, RF outperformed a baseline model which always allocated tracts to the most common group (cross-validated accuracy 0.605 vs 0.439). Alcohol licence density was predominantly used to identify the High-density and Late-night groups. Poverty and income were used to recognise Violent-mix and Vehicle-theft groups.

### 5.2 Research question

Do 'nightlife-type' areas exist – areas where late-night crime concentrates – which also have numerous night-time facilities (bars, night-clubs etc.) and Metro stations? And how do such areas differ from those where daytime crime predominates?

Our analysis shows:

- **Yes** – there is a group of 25 tracts (14.4%) which have around double the midnight crime proportion of the High-density group (30.9% vs 15.2%). This group also has greater numbers of bars and dance facilities than other groups.
- **No** – this is not a distinct nightlife group. As noted earlier, late-night crime also occurs in areas with limited night-time facilities (such as Ward 7). Furthermore, principal component analysis (PCA) undertaken in Project 2 indicated that midnight crime proportion was only weakly related to bar density (r=0.17). Metro variables were not highly important in either RF or SHAP analysis.

Generally, differences between 'nightlife-type' areas and daytime-focused areas relate to times of crime and number of facilities. Whilst the High-density group has comparable levels of crime, it is evening-focused. Another group of tracts has concentrated violent crime – characterised by high levels of poverty and low numbers of facilities. Again, venue regulation is unlikely to help to address this issue.

### 5.3 Practical implications

- **Advisory Neighborhood Commissions (ANCs)** can use our analysis to compare a tract's late-night and violent crime proportions together with the number of facilities to identify similar tracts. When assessing (re)application for licenses, supporting evidence should be obtained to assess whether specific aspects relating to night-time facilities (for example opening hours and security provision) are appropriate for a given area – since late-night crime does not automatically imply that facilities are responsible for it.
- **Mayor's Office of Nightlife and Culture (MONC)** can distinguish between areas where late-night crime occurs in areas with many facilities (and which may be suitable for engaging with stakeholders – including facility owners, local people and agencies) and areas where late-night crime occurs in areas with limited facilities (where other issues are more likely to be relevant).
- **Agencies tackling violent crime** might target the Violent-mix group of tracts – where both violent and gun crime is concentrated and where poverty levels are greatest. As noted above, venue regulation is unlikely to help to tackle this issue.
- **Further work.** The 9 Late-night tracts that were assigned to the High-density group, together with Late-night tracts that have limited facilities, are most helpful for further local analysis.

### 5.4 Limitations

- **Data.** Only one year (2025) of crime data was analysed – and only reported crime is included. Other data (American Community Survey (ACS) – 2020-2024; licenses – 2026; Metro – 2016) relate to different time periods. Locations were generalised to the block level. For some crimes, times were not available or were not provided promptly. Therefore, only crimes reported within 1 day were analysed.
- **Pre-processing.** Tracts with <30 (well timed) crimes were removed (so results relate to tracts with higher numbers of recorded crimes). Tract 9800 (National Mall) – a small ward (17 people) – was also removed from the groupings. For 8 tracts, income data was not available and was imputed.
- **PCA.** Only 3 principal components (explaining 62.9% of variation) were retained – resulting in some loss of information. Clusters varied when using 2 principal components (adjusted Rand index 0.44) but were consistent for k=4 (0.93) and without PCA (0.84). Thus, selection of k=4 required subjective assessment as the various measures did not indicate a specific optimal value.
- **Classification.** With 173 tracts, the relatively small test set (44 tracts) led to somewhat variable results (test accuracy = 0.545). Hyper-parameters were not optimised. And whilst clusters were recognised, accuracy does not confirm that these clusters represent meaningful groupings.
- **Model interpretation.** SHAP analysis was performed only on the 44-tract test set. Variables relating to night-time facilities are inter-related – and so care should be taken when interpreting variable importance. Also, SHAP provides information on model predictions – not on underlying reasons for predictions.

### Future improvements

- Analyse multi-year crime data. Then align license, Metro and ACS data with relevant years.
- Introduce additional variables such as night-time facility opening/closing times, type of alcohol license, land use/zoning details, event schedules and data on night-time population (and/or footfall) – which may help to understand why late-night crime occurs in areas with limited night-time facilities.
- Introduce police data (patrolling and requests for police service) to allow for variations in crime reporting.
- Investigate alternative approaches to cluster identification (for example hierarchical clustering, Gaussian mixtures and location restricted clustering) to assess whether clusters are consistently recognised using different approaches.
- Develop models at a more detailed geographical level (for example block-groups) and/or at an incident level. Perform cross-validated SHAP analysis to analyse all tracts.
