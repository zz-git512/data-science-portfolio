# Zhang YiFan — Data Science Portfolio

## About Me

I am a data science student at the University of Macau (Student ID: mc653871), with a background in finance and insurance. I am developing skills in Python, data analysis, and visualization. My projects focus on turning research questions into clear, reproducible analyses.

## Technical Skills

- Python and pandas
- Data cleaning and exploratory data analysis
- Matplotlib, seaborn and data visualization
- GitHub and project documentation

## Featured Project: Socioeconomic and Hardship Disparities Across New York City Boroughs

### Research Question

How do household income, wages, occupation structure and self-reported difficulties differ across the five NYC boroughs, and how do they compare with New York State and the United States?

### Approach

I inspected the 2017 ACS PUMS person and household files for New York State, mapped PUMA codes to the five NYC boroughs, applied PUMS sampling weights to compute weighted medians and shares, grouped records by occupation category, wage band and age group, and created bar charts, a treemap and a heatmap to compare the patterns.

### Findings and Visualizations

**Median household income by area.**

![Median household income by area](images/income_median_household.png)

Manhattan has the highest weighted median household income (about $85,000) while the Bronx has the lowest (about $36,600); the NYC median (about $60,000) sits below the New York State median (about $67,100).

**Average wage by gender and occupation in NYC.**

![Average wage by gender and occupation in NYC](images/wage_by_gender_occupation.png)

Men's average wage is higher than women's in every major occupation category; the gap is widest in Management, Business, Science and Arts occupations.

**Wage distribution: NYC vs New York State.**

![Wage distribution NYC vs New York State](images/wage_distribution.png)

Both NYC and State wage distributions concentrate in lower bands, with a long upper tail of high earners.

**Occupation composition of the NYC workforce.**

![Occupation composition of the NYC workforce](images/occupation_treemap.png)

The treemap shows each occupation subcategory's weighted share of employment in the NYC workforce.

**Difficulties by age group in NYC.**

![Difficulty rates by age group in NYC](images/difficulty_heatmap.png)

Difficulty rates rise with age, most noticeably for ambulatory, independent-living and self-care difficulties in older groups.

### Limitation

The results describe the 2017 PUMS sample only; they are self-reported, weighted survey estimates rather than a full census, are descriptive rather than causal, and may not generalize to other periods or populations.

### Project Repository

[View the code and README](https://github.com/zz-git512/data-science-project)

### Status

Completed
