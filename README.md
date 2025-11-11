
Insurance Premium Analysis and Recommendations

Project Overview

This project analyzes health insurance data to identify key factors influencing medical charges and provides data-driven recommendations to optimize premium pricing.
The goal is to help an insurance company set competitive yet profitable annual premiums, minimizing risks of underpricing (losses) or overpricing (customer churn).

Business Problem

An insurance provider is facing challenges in accurately setting competitive and profitable annual premiums.
Inaccurate premium calculations (the charges column) can lead to two major issues:

Underpricing: The company loses money when actual medical costs exceed the collected premium.

Overpricing: The company loses potential customers to competitors due to excessively high premiums.

To address this, a predictive data model and insightful analysis are required to estimate individual medical charges based on demographic and health-related information.

Objectives / Research Questions

Determine the average, median, minimum, and maximum charges grouped by sex, smoker status, and number of children.

Identify which region has the highest average charges and which has the largest number of individuals.

Analyze the percentage distribution of smoker vs non-smoker and gender breakdown within each region.

Evaluate the average number of children per region and compare the proportion of individuals with zero children.

Identify the top 3 (smoker, age group, BMI category) combinations with the highest average charges.

Data Description
| Column Name | Description                                                     |
| ----------- | --------------------------------------------------------------- |
| `age`       | Age of the insured individual                                   |
| `sex`       | Gender (male/female)                                            |
| `bmi`       | Body Mass Index                                                 |
| `children`  | Number of dependents covered                                    |
| `smoker`    | Smoking status (Yes/No)                                         |
| `region`    | Residential region (northeast, northwest, southeast, southwest) |
| `charges`   | Individual medical insurance cost (USD)                         |

Tools and Technologies

Python – Data cleaning, transformation, and analysis (pandas, numpy, matplotlib, seaborn)

SQL – Research question analysis and aggregation queries

Power BI / Tableau – Data visualization and dashboard creation

Excel – Summary statistics validation

Analysis and Findings
1. Smoker Impact

Smokers have significantly higher healthcare charges than non-smokers across all demographics.

Highest average charge: $33,869 for Smokers (1), Sex (1), 3 children

Minimum charge for non-smokers: $1,121, vs. smokers often >$13,000
Smoker status is the strongest predictor of high medical charges.

2. Regional Comparison
| Region    | Avg Charges ($) | Observation             |
| --------- | --------------- | ----------------------- |
| Southeast | **14,735**      | Highest average charges |
| Southwest | **12,347**      | Lowest average charges  |

The Southeast region shows significantly higher healthcare costs, suggesting regional healthcare cost disparities.

3. Demographics by Region

Non-smokers dominate across all regions.

Highest male smoker %: Southeast (15.11%)

Lowest smoker proportion: Southwest

Regional health behavior differences likely influence cost variations.

4. Family Composition

Average number of children per individual: ~1.1 across regions

Highest zero-children %: Northeast (45.37%)

Lowest zero-children %: Northwest (40.43%)
Family size distribution is consistent, slightly smaller in the Northeast.

5. High-Cost Subgroups

Among Obese Smokers, age is a major cost driver.

Senior (55+) obese smokers incur average charges of $46,386,
compared to Young Adults (18–34) at $37,788.

Older, obese smokers represent a high-cost, high-risk customer segment.

Recommendations

Smoking Cessation Programs

Implement mandatory, incentivized smoking cessation initiatives.

Focus on group support and periodic tracking to reduce high-cost claims.

Targeted Regional Interventions

Prioritize the Southeast region for health awareness and preventive care funding.

Investigate local pricing, provider rates, and regulatory factors contributing to cost spikes.

High-Risk Group Management

Launch specialized programs for Senior Obese Smokers focusing on:

Smoking cessation

Weight management

Chronic disease screening and intervention

Key Insights Summary

| Insight                | Impact                                                    |
| ---------------------- | --------------------------------------------------------- |
| Smoker status          | Strongest predictor of high medical costs                 |
| Southeast region       | Highest healthcare expenses                               |
| Obese + Older + Smoker | Highest cost subgroup                                     |
| Family size            | Minimal influence on charges                              |
| Gender                 | Secondary factor, less significant than smoking or region |
