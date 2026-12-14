# DATA 205 Capstone Project - Fall 2026
## Creator: Moutaz Mohamed


### Introduction

Unemployment is an indicator of general economic health. However, unemployment doesn’t affect all racial groups or geographic areas equally. Examining how unemployment manifests itself in different racial and geographic populations can help us identify patterns in inequality, economic opportunity, and comparative wealth. Unemployment itself is an important economic measure but viewing unemployment through a racial lens allows us to plainly see racial disparities in unemployment trends. Unemployment's larger impact on minority groups mainly African Americans and Latinos has implications on their ability to obtain employment, accumulate wealth, and avoid debt. I chose to research this topic because it can give us a sense of the general economic health of the nation, our home state of Maryland, and amongst minority groups using statistics and visualization. 

### Objectives
The goal of this project is to:
Examine racial disparities in unemployment within the United States by combining historical national and state-level trends to identify patterns across racial groups and geographic areas.

### Datasets
This project draws on three datasets:

The Unemployment Trends Over Time dataset, obtained from FRED, which contains columns representing the year, the overall unemployment rate, and unemployment rate by racial category, (LNS14000003/White, LNS14000006/African American, LNS14000009/Latino, and LNU04032183/Asian). For my ANOVA analysis however, the FRED dataset needed to be restructured (into the Fredregready dataset), to allow race and year to be treated as variables for my statistical analysis. I reorganized the data into a more analysis friendly structure, by creating columns representing the year, race, and unemployment rate, making it easier to compare unemployment rates across racial groups.

The State Unemployment by Race and Ethnicity dataset, obtained from the EPI, contained quarterly unemployment rates for the United States, all 50 states, and Washington, D.C. I synthesized the available quarterly data into a long format with separate columns for year, quarter, state, race, and unemployment rate.

The Geographic Profile of Employment and Unemployment, sourced from the BLS, contains annual unemployment rates for Maryland and the United States overall by race from 2000 through 2025. The data was organized into separate columns for each geographic area (state) and racial category.

### Tools
Excel (data preparation), Python (statistical testing via pandas, numpy, matplotlib, and statsmodels), and Tableau (visualizations)

### Key Findings
African American unemployment rates appear noticeably higher on a national level
Racial disparities in unemployment persist even on a state level with African American unemployment rates appear noticeably higher across many states (including Maryland)
Using a significance level of 0.05 the results showed that there was significant statistical evidence that average unemployment rates differ among racial groups (p = 2.40 × 10⁻⁶⁰) when accounting for differences across year
National African American unemployment was significantly higher than every other group, 6.72% points higher than Asian, 6.19% points higher than White, and 2.88% points higher than Latino unemployment
Latino unemployment was also significantly higher than both Asian 3.8% and White 3.3% unemployment
While the difference was between White and Asian workers was 0.53%

### Acknowledgements
I would like to thank my DATA 205 instructor, Professor Perine, for her guidance and feedback throughout this project. I would also like to thank my DATA 205 classmates and Professors Alraee and Saidi for their support and suggestions. I am also grateful to the individuals and organizations that made their data publicly available, particularly the U.S. Bureau of Labor Statistics (BLS), Federal Reserve Economic Data (FRED), and Dr. Valerie Wilson of the Economic Policy Institute (EPI).

