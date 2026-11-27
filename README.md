# U.S. Health and Poverty Analysis (NHANES) | Python
![Cover image](cover_image.png)

## Introduction:
This project explores the relationship between income and health in the United States using data from the National Health and Nutrition Examination Survey (NHANES), a program run by the Centers for Disease Control and Prevention (CDC) that combines interviews and physical examinations to assess the health and nutrition of people in the U.S.

The analysis asks a simple but important question: do adults living closer to or below the poverty line have worse health than higher-income adults, and does this gap hold across age groups?

The findings can help public health organizations, non-profits and policymakers understand where health support is needed most.

## Project Overview:
The dataset is a 10,000-row extract of NHANES with 76 variables covering demographics, body measurements, health conditions and lifestyle. The project was completed in four parts:

1. **Data Cleaning:** preparing a reliable dataset with one record per person
2. **Exploratory Data Analysis:** summary statistics, histograms, scatter plots and contingency tables
3. **Statistical Analysis:** distribution assessment, outlier removal and a demonstration of the central limit theorem
4. **Data Question:** comparing self-rated health, diabetes and obesity across four poverty groups and three age bands

## Tools & Technologies Used:
- Python: for data cleaning, analysis and visualization
- pandas & NumPy: for data manipulation and calculations
- Matplotlib: for charts and visualizations
- SciPy: for statistical analysis
- Jupyter Notebook: for documenting the full analysis

## Skills Demonstrated:
🧹 Data Cleaning & Transformation

📊 Data Visualization

📈 Statistical Analysis (Confidence Intervals, Z-scores, Central Limit Theorem)

🔍 Missing Data Analysis

🗒️ Insight Documentation & Reporting

## Data Cleaning Highlights:
- **Removed duplicate records:** the extract contained repeated records for the same people. Removing them reduced 10,000 rows to **6,779 unique participants**, so no one was counted more than once.
- **Kept only useful variables:** reduced 76 variables to 19 by removing repeated, mostly empty or unrelated columns.
- **Fixed missing age groups:** 249 participants with no age group were all aged 80+, so they were correctly assigned to the 70+ group.
- **Created new variables:** combined two smoking questions into one smoking status (never, former, current) and grouped income into four poverty levels (below poverty, near poverty, middle income, higher income).
- **Checked missing values fairly:** many questions were only asked of certain age groups. Once people who were never asked were excluded, missing values for education dropped from 31.5% to 0.2%, showing the data was far more complete than it first appeared.
- **Removed outliers within age groups:** extreme values were identified by comparing each person with others of a similar age, so healthy young children were not wrongly flagged as outliers against adults.

## Analysis Report:

### Who is in each poverty group?
The analysis included 4,288 adults aged 20 and over. Adults below the poverty line were noticeably younger (average age 41.5) than other groups (average ages 47.7 to 49.3). Because health usually worsens with age, a simple comparison could actually **understate** health problems in the poorest group.

### Self-rated health
- **31.5%** of adults below the poverty line reported fair or poor health, compared with only **7.8%** of higher-income adults (about four times higher).
- The share fell steadily at each income level, and the gap held in **every age group**: 20 to 39 (20.5% vs 5.0%), 40 to 59 (43.7% vs 7.8%) and 60+ (44.2% vs 10.6%).

![Health measures by poverty group](health_by_poverty.png)

![Self-rated health by poverty group](self_rated_health.png)

### Diabetes
- Diabetes was lowest among higher-income adults (8.8%).
- Within age groups, the gap became clearer: among adults aged 40 to 59, **18.0%** of those below the poverty line had diabetes, compared with **6.8%** of higher-income adults. Among adults 60+, it was 32.9% vs 19.9%.
- This pattern was hidden in the overall numbers because the poorest group is younger on average.

![Health measures by age band](health_by_age_band.png)

### Obesity and BMI
- Obesity was lowest among higher-income adults (31.8%), compared with 36.7% to 38.7% in other groups.
- Typical BMI differed only slightly between groups, suggesting income relates more to whether adults cross the obesity threshold than to their typical weight.

### Central Limit Theorem Demonstration
Blood pressure readings were right-skewed, but when **10,000 random samples of 50 people** were drawn, the sample averages formed a normal bell shape centred on the true average (118.00 vs 117.98 mmHg). This demonstrates the central limit theorem in practice.

![Sampling distribution of mean blood pressure](sampling_distribution.png)

## Conclusion:
Adults living closer to or below the poverty line have worse health than higher-income adults, and for most measures the gap holds across age groups. The clearest difference is in self-rated health, where adults below the poverty line are about four times as likely to report fair or poor health.

## Recommendation:
- **For Public Health Organizations:** prioritize health support and outreach for low-income communities, especially adults aged 40 and over.
- **For Non-profits:** combine income support programs with health screening, particularly for diabetes.
- **For Analysts:** always compare groups within age bands, as overall numbers can hide important patterns.

## Limitations:
These results show associations, not proof that poverty causes poor health. Other factors such as education, access to healthcare and lifestyle may contribute. Self-rated health and diabetes are self-reported, and some age-band groups are small.

## References:
- Centers for Disease Control and Prevention. (n.d.). *National Health and Nutrition Examination Survey*. https://wwwn.cdc.gov/nchs/nhanes/
- Pruim, R. (2015). *NHANES: Data from the US National Health and Nutrition Examination Study* (Version 2.1.0). https://CRAN.R-project.org/package=NHANES
