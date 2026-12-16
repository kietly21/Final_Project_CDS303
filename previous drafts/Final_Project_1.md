# Crime Analytics in Washington, D.C.
**Final Project 1 (Session 1): Paper summary, variable selection and supplementary dataset**

**Team:** Myles Lewis, Kiet Ly · CDS 303 Data Mining

## 1. Project overview

Our team is applying an end-to-end explainable cluster analysis to crime in Washington, D.C. (DC). The framework has four steps: data preprocessing, dimensionality reduction, clustering, and classification for explainability. We group areas of the city by when and how crime happens, and then use a classifier to explain what separates the groups.

**Research question.** Are there "nightlife" type areas where crime concentrates late at night, and how do they differ from areas with daytime-dominant crime?

**Team members.** Myles Lewis and Kiet Ly.

## 2. Our dataset

**Dataset:** Crime Incidents in 2025
**Provider:** Metropolitan Police Department (MPD) of DC, published on DC Open Data
**Source:** https://opendata.dc.gov/datasets/74d924ddc3374e3b977e6f002478cb9b_7/explore

Each row is one reported crime incident. The file has 24,156 incidents and 25 columns. The main columns are:

- **When:** START_DATE (when the incident started) and REPORT_DAT (when it was reported), both in UTC (Coordinated Universal Time), and END_DATE.
- **What:** OFFENSE (9 categories: theft/other, theft from auto, motor vehicle theft, robbery, assault with a dangerous weapon, burglary, homicide, sex abuse and arson) and METHOD (gun, knife or others).
- **Where:** CENSUS_TRACT, BLOCK_GROUP, WARD, ANC (Advisory Neighborhood Commission), DISTRICT, PSA (Police Service Area), NEIGHBORHOOD_CLUSTER, VOTING_PRECINCT, BID (Business Improvement District), BLOCK, LATITUDE, LONGITUDE and the coordinate fields X, Y, XBLOCK and YBLOCK.
- **Identifiers:** CCN (Central Complaint Number), OBJECTID and OCTO_RECORD_ID.

Locations are anonymized to the block level. Most incidents started in 2025 (23,949 of 24,156), and the rest started earlier but were reported in 2025.

## 3. Paper summary

**Paper:** Alvarez-Garcia, M., Ibar-Alonso, R., & Arenas-Parra, M. (2024). A comprehensive framework for explainable cluster analysis. *Information Sciences*, 120282. https://doi.org/10.1016/j.ins.2024.120282

### Why clustering results need interpretation

Clustering is unsupervised. It sorts observations into groups but does not say what the groups mean. A list of cluster numbers is not knowledge until someone can describe what makes each group different. The paper also points out that results are only as good as the data behind them, so the framework deals with data quality before the clustering as well as with explanation after it.

### The four steps

1. **Data preprocessing.** Prepare the data so that errors do not drive the result. This covers handling missing values (imputation) and detecting outliers.
2. **Dimensionality reduction.** Real datasets have many variables, often a mix of numerical and categorical ones, and many of them overlap. This step compresses them into a smaller number of components that keep most of the information, which removes redundancy and noise and makes distances between observations more meaningful. The paper uses methods suited to mixed data, such as factor analysis of mixed data (FAMD) and multiple factor analysis (MFA).
3. **Clustering.** Group the observations using the reduced data. This step includes choosing the algorithm and the number of clusters, and checking that the groups are of good quality.
4. **Classification.** After the cluster labels exist, treat them as the target of a supervised model that predicts each observation's cluster from the variables.

### How classification helps explain the clusters

A cluster label is only a number. A classifier shows which variables are useful for telling the clusters apart. If it predicts the labels accurately, the variables really do describe the clusters. Its importance scores and explanations then show which variables define each group and how. This turns the clusters into profiles that a person can read.

There is one caution. If the classifier uses the same variables that created the clusters, it only characterizes the clustering and does not independently confirm it, because the labels were built from those variables. Cluster labels must never be used as input features.

The four steps can be used one after another or on their own. The paper shows the framework on large-scale assessments in education.

## 4. Variable selection

### Variable-selection table

| Variable | Description and unit | Data type | Proposed role | Rationale / preparation needed |
|---|---|---|---|---|
| START_DATE | Date and time the incident started (UTC, Coordinated Universal Time) | Datetime | Source for clustering inputs | Convert to Eastern time, then derive hour, weekday, and month. Keep only incidents that started in 2025 |
| REPORT_DAT | Date and time the incident was reported (UTC) | Datetime | Filter only | Used to drop incidents reported long after they started. Not a feature |
| Hour-of-day shares (per tract) | Proportion of a tract's incidents in each time block, such as 4-hour blocks | Numerical | Clustering input | Derived from START_DATE. Proportions rather than counts, so clusters reflect timing and not crime volume |
| Weekend share (per tract) | Proportion of a tract's incidents on Saturday or Sunday | Numerical | Clustering input | Derived from START_DATE |
| Seasonal share (per tract) | Proportion of a tract's incidents in each season | Numerical | Clustering input | Derived from START_DATE. Drop it if it adds noise |
| OFFENSE | Crime type (9 categories, such as theft, robbery, assault with a dangerous weapon) | Categorical | Classification input | Convert to per-tract offense shares. Merge ARSON (4 rows) into an "other" group |
| METHOD | Method used: GUN, KNIFE, or OTHERS | Categorical | Classification input | Convert to per-tract gun share and knife share |
| CENSUS_TRACT | Census tract identifier | Categorical | Aggregation key | Unit of analysis. Drop the 6 rows with a missing tract |
| Incident count (per tract) | Total incidents in the tract | Numerical | Contextual (filter) | Used to set a minimum number of incidents per tract (for example 50). Not a clustering feature |
| WARD, DISTRICT, PSA (Police Service Area), ANC (Advisory Neighborhood Commission), NEIGHBORHOOD_CLUSTER | Other DC geographic units | Categorical | Contextual | Used to interpret and map the clusters afterward. NEIGHBORHOOD_CLUSTER is a DC geography, unrelated to our cluster analysis |
| SHIFT | Shift label: DAY, EVENING, or MIDNIGHT | Categorical | Exclude from clustering | Assigned by report time, not incident time, so it would mix up when crimes occur and when they are reported. Used only as a cross-check |
| LATITUDE, LONGITUDE | Incident location (degrees) | Numerical | Contextual | For mapping clusters. Locations are anonymized to the block level |
| X, Y, XBLOCK, YBLOCK, BLOCK, BLOCK_GROUP, VOTING_PRECINCT, BID (Business Improvement District), END_DATE | Duplicate location fields or sparse fields | Mixed | Exclude | Redundant with other columns, or mostly missing (BID is missing for about 80% of rows) |
| CCN (Central Complaint Number), OBJECTID, OCTO_RECORD_ID | Record identifiers | Identifier | Exclude | Identifiers carry no information about crime patterns. OCTO_RECORD_ID is entirely empty. Remove duplicate CCN rows (3 homicide cases appear twice) |
| Cluster label | Cluster assignment produced later | Categorical | Classification target | Created after clustering. Never used as an input feature |

### Discussion

**How the clustering variables relate to the research question.** A "nightlife" area is defined by when its crime happens, so the clustering inputs describe timing: the share of a tract's incidents in each time block of the day, the weekend share, and possibly the seasonal share. We use proportions instead of counts, so that tracts group by the shape of their crime over time and not by how much crime they have. Late-night and weekend-night shares are the variables that most directly separate a nightlife pattern from a daytime one.

**Candidate predictors for the classification step.** The classifier should explain the clusters with variables that did not create them. The candidates are the per-tract offense shares (from OFFENSE) and the gun and knife shares (from METHOD), which show whether late-night clusters are more violent. Variables from our supplementary dataset, described in Section 5, add a second source of comparison.

**Variables to exclude.** We exclude record identifiers (CCN, OBJECTID and OCTO_RECORD_ID), duplicate location fields (X, Y, XBLOCK, YBLOCK, BLOCK, BLOCK_GROUP and VOTING_PRECINCT), and sparse fields (BID and END_DATE). We also exclude SHIFT, because it is assigned by report time and not by when the incident happened. The other DC geographic units are kept only to interpret and map the clusters afterward.

**Preparation needs.**
- **Time and filtering:** convert timestamps from UTC to Eastern time, keep incidents that started in 2025, and use REPORT_DAT to drop incidents reported long after they started.
- **Missing and duplicate records:** drop the 6 rows with no census tract, and remove the duplicate CCN rows (3 homicide cases appear twice).
- **Categorical variables:** turn OFFENSE and METHOD into per-tract shares, so no separate categorical encoding is needed. Merge ARSON (4 rows) into an "other" group.
- **Scaling:** standardize the clustering variables before dimensionality reduction and clustering, so that no variable dominates because of its scale.
- **Small tracts:** set a minimum number of incidents per tract, because shares based on very few incidents are unreliable.

**Important note on classification.** Cluster labels are produced after clustering and are never used as input features. In our plan the clustering uses timing variables and the classification uses offense and method variables, which are different. Classification can therefore act as an independent check of the clusters. If we later classify with the same variables used for clustering, we will say that this only characterizes the clustering result.

## 5. Supplementary dataset

### Research question
Are there "nightlife" type areas where crime concentrates late at night, and how do they differ from areas with daytime-dominant crime?

### Boston Crime Report

**Provider:** Boston Police Department, issued by the City of Boston Department of Innovation and Technology.
**Link:** https://data.boston.gov/dataset/crime-incident-reports-august-2015-to-date-source-new-system
**Description:** This dataset contains crime reports collected by the Boston Police Department. It records information about the types of crime and when and where each occurred. It includes variables such as OCCURRED_ON_DATE, OFFENSE_CODE, HOUR, DAY_OF_WEEK, MONTH, DISTRICT, REPORTING_AREA and OFFENSE_DESCRIPTION, all of which help connect this supplementary dataset to our DC dataset.

### Relevant variables

| Boston variable | Description | DC correlation | Role/purpose |
|---|---|---|---|
| OCCURRED_ON_DATE | Date and time the incident could have taken place. | START_DATE | Used to define night-time and daytime. We turn it into each subdivision (late-night, evening, and daytime), so that it groups by when crimes occur. Also lets us label the resulting clusters (nightlife vs. daytime dominant) and compare their timing in DC and Boston. |
| OFFENSE_CODE, OFFENSE_DESCRIPTION | Category and seriousness of the offense | OFFENSE | Classification inputs are matched to DC's groups; OFFENSE_DESCRIPTION ensures accurate comparison of offenses. |
| DISTRICT, REPORTING_AREA | Which part of the city the crime is located in. | DISTRICT, PSA | Describes where each cluster occurred. |
| HOUR, DAY_OF_WEEK, MONTH | Hour, day and month the incident occurred. | START_DATE | DAY_OF_WEEK measures weekend-night share, which separates actual nightlife areas from areas that are busy late on weeknights for different reasons. We use these to cross-check whether there are any time mistakes. |
| SHOOTING | Whether shootings were involved in the crime. | METHOD | Measures how severe crime may be in each section. Helps answer whether late-night clusters are more violent. Closely related to the DC gun share, but not identical. |

### How it could contribute to our research question or cluster interpretation

This additional dataset from Boston adds:

**i. Comparative test.** Finding a nightlife cluster in DC may demonstrate something specific to DC. But if a similar and comparable city, like Boston, also produces a group of clusters with unusually high late-night crime, it may support the idea that nightlife areas are a recognizable pattern.

**ii. Interpretation.** If nightlife clusters in both cities display an offense profile that differs from the daytime-dominant cluster, the interpretation is likely to be more convincing. For instance, we hypothesize that late-night clusters have a larger number of violent crimes and that daytime clusters have fewer. If similar patterns appear in Boston, this could strengthen our interpretation. However, if DC and Boston disagree, that points to city-specific factors, like differing regulations and areas.

### How it could connect to our current data

**i. Shared features.** Both cities' datasets include similar features that have the same definitions, including when crimes occurred, types of offenses, and their geographic locations. Only 2025 crime incidents are used, to keep a consistent time period. Timestamps are converted into Eastern local time, considering both Eastern Standard Time and Eastern Daylight Time, before creating standardized time variables like hour, day, and month.

**ii. Offense classification.** Boston's OFFENSE_CODE and OFFENSE_DESCRIPTION are used to help group offenses into categories, like violent, property, and other crimes. Similarly, Washington, D.C.'s OFFENSE variable can be used to create comparable offense categories. This allows us to analyze whether varying methods of crime are correlated with nighttime and daytime dominant zones in both cities.

**iii. Geographic.** The two datasets hold different geographic identifiers. Washington, D.C., uses census tracts (small subdivisions of a county), while Boston provides reporting areas and police districts. Even though these geographic units cannot be directly matched, we can examine each city independently and compare the resulting crime pattern at its own geographic level.

## 6. Project updates

- **Session 1 (this page):** paper summary, variable selection and supplementary dataset. (Boston dataset removed from plan)
- **Final Project 2:** data integration, research question and principal component analysis (PCA): [Final_Project_2.md](Final_Project_2.md).
- **Final Project 3:** clustering, characterization, classification, SHAP (SHapley Additive exPlanations) and discussion: [Final_Project_3.md](../Final_Project_3.md).
