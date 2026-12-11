# Crime, Perception & Crime Media Visual Analytics Dashboard
This project investigates the spatial and temporal relationships between recorded crime, public perceptions of policing, and crime-related media coverage across London.
**Live demos (MUST BE OPENED ON DESKTOP)**  
[![Open Crime vs. Perception Dashboard](https://img.shields.io/badge/Open%20Crime%20vs.%20Perception-View%20Dashboard-brightgreen?cacheSeconds=1)](https://eboniethomas16.github.io/Crime-Perception-Headlines-Visual-Dashboard/pages/index_dashboard_perception_crime.html)

[![Open Crime & Headline vs. Perception Dashboard](https://img.shields.io/badge/Open%20Crime%20%26%20Headline%20vs.%20Perception-View%20Dashboard-brightgreen?cacheSeconds=1)](https://eboniethomas16.github.io/Crime-Perception-Headlines-Visual-Dashboard/pages/index_dashboard_headline_perception_crime.html)



## Perception vs Crime Dashboard Preview
![Perception vs Crime preview](https://cdn.jsdelivr.net/gh/eboniethomas16/Crime-Perception-Headlines-Visual-Dashboard@main/dashboard_survey/photos/d1_dashboard_v2.png)  
## Crime and Headline vs Perception Dashboard Preview
![Headline Perception preview](https://cdn.jsdelivr.net/gh/eboniethomas16/Crime-Perception-Headlines-Visual-Dashboard@main/dashboard_survey/photos/d2_dashboard_v2.png)


**Short description:** Interactive D3.js dashboards exploring relationships between news headlines, Metropolitan Police crime counts and public perception (MOPAC). Click a badge or image to open the live demo.

**How to use**
1. Click a **Live demo** badge or the preview image to open the dashboard.  
2. Use the borough selector and time slider to explore perception vs recorded crime.  
3. For headline analysis, select a crime type to view headline‑level media signals and perception residuals.

## Research Aim

This project investigates the spatial and temporal relationships between recorded crime, public perceptions of policing, and crime-related media coverage across London.

Two interactive, web-based visual analytics dashboards were developed using **D3.js**, integrating Metropolitan Police Service (MPS) crime records, MOPAC Public Attitude Survey data, and a ten-year corpus of crime-related news headlines extracted from the GDELT Project.

The project's primary objectives are to:

- **Data Integration:** Consolidate disparate crime, perception, and media datasets into a unified analytical framework.
- **Divergence Analysis:** Develop a Hybrid Signed Jensen–Shannon Divergence (S-JSD) algorithm to quantify the magnitude and direction of distributional discrepancies.
- **Statistical Modelling:** Apply simple and multiple linear regression to evaluate the relationships between recorded crime, headline volume, and public perceptions of policing.
- **Natural Language Processing (NLP):** Process and classify crime-related news headlines into corresponding crime categories.
- **Interactive Visual Analytics:** Develop coordinated, interactive visualisations to reveal spatial and temporal patterns, discrepancies, and anomalies.
- **Evidence-Based Decision Making:** Support policymakers, researchers, and residents in interpreting crime trends, identifying potential misconceptions, and facilitating informed public dialogue about crime and policing in London.

## Key Findings & Conclusions

This project investigated the relationship between recorded crime, public perceptions of policing and crime-related media coverage across London, using statistical modelling, regression diagnostics and visual analytics.

### RQ1 — To what extent do public perceptions of policing align with actual crime rates across London’s boroughs?

- Public perceptions of policing demonstrated limited alignment with recorded crime across London's boroughs.
- High-salience violent offences exhibited stronger alignment, with moderate R² values and statistically significant relationships in selected models.
- Most borough-level models demonstrated low explanatory power, alongside heteroskedasticity and non-normal residuals, suggesting that public perceptions are influenced by factors beyond recorded crime alone.

**Conclusion:** Public perceptions of policing are not consistently reliable indicators of actual crime levels. Alignment varies considerably across boroughs and crime categories.

### RQ4 — To what extent do crime-related news headlines amplify or distort the prevalence of different crime categories compared with recorded crime data in London?

- Crime-related headline volume provided additional explanatory power for high-salience offences, including lethal incidents, gun crime and drug offences.
- Lower-salience property offences, such as burglary and arson, demonstrated minimal headline influence.
- Discrepancies between media emphasis and recorded crime were associated with variations in public perception.

**Conclusion:** Media amplification is selective and crime-type dependent, potentially distorting public perceptions relative to recorded crime prevalence.

### RQ5 — Are there identifiable time periods where public perception of policing diverges significantly from actual crime and crime-media trends?

- Quarterly residual analysis and influence diagnostics, including Cook's Distance, identified periods of pronounced divergence between public perceptions and recorded crime.
- These discrepancies were episodic rather than consistent over time.
- Changes in media emphasis, potential structural breaks, serial dependence and model instability emerged as possible explanations requiring further investigation.

**Conclusion:** Periods of perception–crime divergence can be identified through temporal and statistical diagnostics, although their underlying causes require further validation.

## Statistical Methodology & Algorithms

The analytical pipeline implements three complementary statistical methods to quantify divergence between recorded crime, public perceptions of policing, and crime-related media coverage.

### Distributional Divergence

- Kullback–Leibler Divergence (KL)
- Jensen–Shannon Divergence (JSD)
- Proportional distribution normalisation
- Directional sign estimation
- Custom Hybrid Signed Jensen–Shannon Divergence (S-JSD)

The custom Hybrid S-JSD algorithm combines global distributional divergence with category-specific direction to identify over- and under-representation across boroughs, crime categories and time periods.

### Regression Modelling

- Ordinary Least Squares (OLS)
- Simple Linear Regression
- Multiple Linear Regression
- Logit transformation of perception proportions
- Logarithmic transformation of crime and headline counts
- Signed residual analysis
- Quarterly residual aggregation

The baseline regression model estimates public perception using recorded crime counts, while the extended model incorporates headline volume to assess its additional explanatory power.

### Model Evaluation & Statistical Diagnostics

- Coefficient of Determination (R²)
- Adjusted R²
- Coefficient significance testing (t-statistics and p-values)
- Durbin–Watson autocorrelation test
- Breusch–Pagan heteroskedasticity test
- Shapiro–Wilk normality test
- Cook's Distance
- Leverage analysis
- HC3 heteroskedasticity-robust inference
- Q–Q plots
- Residual variance, skewness and kurtosis

These diagnostics assess model reliability, statistical assumptions, influential observations and temporal periods of divergence.

### Descriptive Statistics & Normalisation

- Population-adjusted crime rates per 100,000 residents
- Monthly and fiscal-quarter aggregation
- Mean perception percentages
- 12-month percentage changes
- Pre- and post-survey comparative analysis

The resulting statistical outputs are integrated into two interactive D3.js dashboards to support spatial analysis, temporal exploration and evidence-based interpretation of crime, media and public perception trends.

## Overall Conclusion

Public perceptions of policing across London reflect a complex relationship between recorded crime, selective media amplification and temporal fluctuations.

The analytical pipeline successfully identified:

- **Selective alignment** between public perceptions and recorded crime.
- **Crime-type-dependent media amplification.**
- **Temporal periods of pronounced perception–crime divergence.**
- **Limitations of recorded crime as a standalone predictor of public perception.**

These findings highlight the importance of integrating crime statistics, media coverage and public perception data when evaluating policing effectiveness and communicating crime trends to the public.



**Repository contents**
- `/notebooks` — data cleaning and regression notebooks.  
- `/scripts` — pipeline scripts (GDELT ingestion, NLP preprocessing).  
- `/pages` — deployed dashboard pages (GitHub Pages).
- `/Source Code` — Python code used for Data Mining and Regression Analysis for the Dashboards
