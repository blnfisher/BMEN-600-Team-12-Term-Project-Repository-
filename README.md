# BMEN-600-Team-12-Term-Project-Repository-
Repository for the BMEN 600 final term project

# BMEN 600 Project
## Team 12: AA (Anti-Android) Meeting
### Tala A., Brendan N.F., Jessica T., Irene Y.

# December 4 - Final Report Submission
### Research Question
How is health expenditure per capita associated with life expectancy at birth across countries from 2000 to 2021? 

### Dataset Access Instructions
1.	Download "country_year_data.csv" and “WHS2026_DATADOWNLOAD.csv” files \
2.	Open "life_expectancy_health_expenditure_colab_updated.ipynb" file \
3.	Run all cells, and when prompted, upload the CSV file \
4.	Receive the following visualizations (optional cell to download a ZIP containing .png files): \
a.	"health_expenditure_vs_life_expectancy.png", \ 
b.	"life_expectancy_per_expenditure_by_year.png", \
c.	“Regional Average Health Expenditure vs Life Expectancy (2000-2021).png”, \
d.	“Healthcare Efficiency by WHO Region (2000-2021).png”, \
e.	“Observed vs Predicted Life Expectancy.png”, \
f.	“Regional Effects Relative to Africa.png”, \
g.	“Countries Performing Better or Worse Than Expected Based on Spending and Region.png”, \
h.	“Healthcare Spending and Life Expectancy by Region (Log Scale).png”, \
i.	“Predicted Life Expectancy by WHO Region (Mixed Effects Model 2.png”, \
j.	“Regional Improvement in Life Expectancy (2000-2021).png”, \
k.	“Healthcare Spending Efficiency (2000-2021).png”, \
l.	“Impact of Healthcare Spending by Region.png”, and \
m.	“Mortality Profiles Across 20 Countries” \
5.	Open ZIP file to download figures

### Dataset Availability
The WHO life-expectancy data, Global Health Expenditure Database, and World Health Statistics data are open access sources through WHO’s public data platforms and can be downloaded without registration or a formal data-access application. 

### AI-Assisted Work
We used OpenAI to combine and organize our dataset to create the "country_year_data.csv" file. We also used OpenAI to develop the Google Colab code to create visualizations from the data we collected from the WHO dataset. Google Colab was used to generate and run our code to create our figures. Gemini was used to edit down data interpretations and produce a cohesive analysis.

### Author Contributions for Midterm Research Plan
Tala contributed to the abstract, introduction, results, discussion, and conclusion. Brendan developed the code and contributed to the methods and evaluation. Jessica contributed to the dataset description, development of the code, responsible use, methods, and evaluation. Irene contributed to the abstract, introduction, background research, responsible use, discussion and conclusion.

# November 6
### Team Plan & Progress for Reading Week

### Evidence of Progress
We worked on dividing up our roles and tasks for the final report and oral presentation. We also continued discussions on how we will segment our data (i.e. by continent, demographic, health condition) so that we can continue developing our code for statistical analysis and data visualization.

### Peer Checkpoint (12 <-> 16)
1) Groups 12 and 16 were paired together because our research is similar in terms of methodology and analysis.
2) We got some suggestions in terms of analysis and model types such as using regression and random-forest models in addition to our planned statistical tests. It may also be interesting to segment the data by demographics and health conditions.

### Reading Break Work Plan
We will all start working on our final report and oral presentation (roles as seen below). Continue developing Google Colab code to create more visualizations for different regions (ex: by continent). Brendan and Jessica will determine appropriate statistical tests to provide results for our research question.

### Final Report Roles
Abstract: Irene \
Introduction: Irene/Tala \
Dataset & Methods: Brendan & Jessica \
Results: All \
Discussion: All \
Conclusion: Brendan & Jessica 

### Roles - Oral Presentation
Research question - Irene/Tala \
Data analysis and workflow - Brendan/Jessica \
Results and Discussion - All 

### Implementation of feedback from Midterm Research Plan
Clarify plans to adjust expenditure values based on inflation. Could the decline in Figure 2 reflect increasing prices due to inflation? \
Define planned statistical models and comparisons \
Use more AI in statistical analysis (i.e. coding) and compare findings to more peer-reviewed papers.

# October 15 - Midterm Research Plan
### Research Question
Is healthcare expenditure positively associated with various categories of life expectancy across countries using WHO (World Health Organization) Global Health Observatory data?

### Dataset Access Instructions
1. Download "country_year_data.csv"
2. Open "life_expectancy_health_expenditure_colab.ipynb" file
3. Run all cells, and when prompted, upload the CSV file
4. Receive the "health_expenditure_vs_life_expectancy.png" and "life_expectancy_per_expenditure_by_year.png" in one zip file downloaded locally to computer
5. Open zip file to download figures

### Dataset Availability
The WHO life-expectancy data, Global Health Expenditure Database, and World Health Statistics data are open access sources through WHO’s public data platforms and can be downloaded without registration or a formal data-access application. 

### AI-Assisted Work
We used OpenAI to combine and organize our dataset to create the "country_year_data.csv" file. We also used OpenAI to develop the Google Colab code to create the two preliminary figures. Google Colab was used to generate and run our code to create our preliminary figures. 

### Author Contributions for Midterm Research Plan
Tala contributed to the introduction and preliminary results. Brendan developed the code and contributed to the methods and evaluation. Jessica contributed to the dataset description, responsible use, methods, and evaluation. Irene contributed to the introduction, background research, and responsible use.

# October 2 
## Project Decision
GO — We are proceeding with "Is health-care expenditure associated with life expectancy across countries using WHO Global Health Observatory data?" and the WHO dataset.

## Task - Lead(s) 

Literature Review and Background Research  - Tala, Irene \
Dataset Interpretation - Jessica, Irene \
Dataset cleaning/preprocessing - Brendan, Irene \
Analysis (statistics, machine learning, etc.) - Brendan, Jessica \
Validation and Evaluation - Irene, Tala \
Interpretation - Tala, Jessica \
Documentation and Reproducibility - Jessica, Brendan

# September 26
## Candidate Project 1
### Biomedical Problem
Investigate health care problems and general health.
### Possible Research Question
Is health-care expenditure associated with life expectancy across countries using WHO Global Health Observatory data?
### Dataset
https://www.who.int/data/gho?utm_source=chatgpt.com 
### Biggest Uncertainty
Our biggest uncertainty is whether the association differs between high- and low-income countries.
## Candidate Project 2
### Biomedical Problem
Leading causes of infant death 
### Possible Research Question
Are declines in Canadian infant mortality occurring across many leading causes of death, or is the overall decline mainly driven by large decreases in only a few causes?
### Dataset
https://www150.statcan.gc.ca/n1/en/type/data?text=infant+mortality&HPA=1
### Biggest Uncertainty
Declines in Canadian infant mortality are occurring across many leading causes of death
## Current Decision
We are currently leaning toward:
Disparities in health expenditure.
Because:
Uncertainty is more straightforward.
