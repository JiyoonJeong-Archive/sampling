# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `#`

Describe the purpose of your survey:
```
The purpose of this survey is to identify the primary drivers behind the high employee turnover rate occurring within entry- and lower-level positions at our company. By gathering feedback on specific workplace stressors, management support, and career growth, the survey aims to uncover actionable insights to enhance employee satisfaction and design data-driven retention strategies.
```

Describe your target population, sampling frame, sampling units, and observational units:
```
- Target Population: All current entry- and lower-level employees across all departments within the company.
- Sampling Frame: A list of all active entry- and lower-level employee email addresses, provided by the Human Resources (HR) corporate database.
- Sampling Units: Individual entry- or lower-level employees selected from the HR roster.
- Observational Units: The individual entry- or lower-level employee who fills out the questionnaire and provides responses about their personal workplace experiences.
```

Your 5-10 question survey:
```
1. Which department do you currently work in? (Closed question - choose one or more from: the list of all departments in the company)

2. How long have you been employed at this company? (Closed question - choose one from: Less than 6 months, 6-12 months, 1-1.5 years, 1.5-2 years, More than 2 years)

3. Since joining the company (or, if you have been employed for more than two years, within the past two years), have you ever considered leaving the company? (Closed question - choose one from: Yes / No)

4. (If you answered "Yes" to Question 3) Which of the following factors, if any, have caused you to consider leaving the company within the past three months?
(Select all that apply + open question)
- Lack of clear career advancement opportunities
- Inadequate compensation and benefits
- Poor work-life balance
- Lack of recognition from management
- Other (please specify: ____________)

5. On a scale of 1 to 5, how satisfied are you with the mentorship and guidance you receive from your supervisor?
(Closed question - choose one from: 1 = Very Dissatisfied to 5 = Very Satisfied)

6. On a scale of 1 to 5, how satisfied are you with the company's physical work environment and facilities?
(Closed question - choose one from: 1 = Very Dissatisfied to 5 = Very Satisfied)

7. On a scale of 1 to 5, how satisfied are you with the company's welfare programs, administrative systems, and/or organizational support?
(Closed question - choose one from: 1 = Very Dissatisfied to 5 = Very Satisfied)

8. On a scale of 1 to 5, how satisfied are you with your compensation, performance bonuses, and/or performance evaluation process?
(Closed question - choose one from: 1 = Very Dissatisfied to 5 = Very Satisfied)

9. What specific changes or improvements could our company implement to directly increase your daily job satisfaction and long-term commitment to your team? (Open question)
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
1. Sample type:
A stratified design using probability sampling was used. Each of the ten Canadian provinces is divided into geographic strata, and sample allocation is balanced to achieve precision for both national- and provincial-level estimates. Also, a sub-sampling framework was employed where respondents identified as volunteers complete a long interview, while non-volunteers are randomly split to receive either a long or a short interview.

2. Sample size:
Target sample size: 20,000; Actual sample size (the number of actual respondents excluding rejected records): 16,149.

3. Target population:
All individuals 15 years of age and older living across the ten provinces of Canada. (excludes full-time residents of institutions (individuals residing there for more than six months), residents of First Nations reserves, and members of the Canadian Armed Forces.)

4. Sampling frame:
A sampling frame combining landline and cellular telephone numbers, grouping telephone numbers associated with the same physical address to optimize coverage of households. 

5. Survey mode(s):
An internet-based self-response option (Electronic Questionnaire), combined with traditional Telephone Interviewing (Computer Assisted Telephone Interviewing) 

6. Timeline:
12 months preceding the specific interview date. The data collection took place over a 4-month period (from September to December 2018). The official processed data tables were released to the public on January 26, 2021.

7. Response rate:
Approximately 59.5% (individual-level response rate) 

8. Weights:
Because only a single household member aged 15 or older was randomly selected per household, the individual selection probability was: P(Selection) = P(Household selection) * 1/N_adults
Every responding individual 'i' in stratum 'h' is assigned an initial base weight 'W_{0,i}', or the inverse of their probability of selection: W_{0,i} = 1/P(Selection)
With an individual response rate of 59.5%, weights were adjusted to avoid underestimating population metrics and non-response bias. The weights of responding units within class 'c' were multiplied by an adjustment factor 'A_c' to compensate for the non-respondents within that same class: A_c = sum(W_0 in all sampled in class c) / sum(W_0 in all respondents in class c)

9. Data processing:
Predefined thresholds and limit values for numerical entries (e.g., volunteer hours and donation amounts) were used for data processing. Also, collected survey profiles were linked to administrative personal tax records (T1, T1FF, or T4) from the Canada Revenue Agency for respondents who did not object.

10. Cleaning, imputation, etc.:
Personal income questions were removed from the active survey. Instead, 81.9% of respondents' income profiles were pulled directly via 2017 T1 Family File (T1FF). For the remaining individuals where matching was unsuccessful, the missing income profiles were resolved using statistical imputation (matching them with demographically similar donors with non-missing variables).

11. Sources of error:
- Non-response error: If those who chose to answer differ systematically from those who did not, there is a risk of non-response bias especially when response rate is low (less than 60%).
- Coverage error: Despite a dual telephone/dwelling frame, it is still difficult to survey the households without phones or individuals who move addresses, which creates coverage gaps.
- Measurement error: There could be minor variations in how respondents interpret and self-report metrics and their tendency to respond more positively/negatively.

12. Limitations, known biases, etc.:
- The unweighted sample is inherently non-representative of the target population due to geographic over-sampling strategies designed for provincial reliability.
- The online survey option (EQ) could create potential mode effects and self-selection biases, since individuals who do not use the internet or prefer not to use electronic platforms may respond differently or decline participation entirely. Same could apply for individuals who don't use their cell phone a lot or receive calls only from their acquaintances.

13. Link to documentation and any additional sources used:
- Statistics Canada - General Social Survey - Giving, Volunteering and Participating (GSS GVP): https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234
- Odesi Data Portal (GSS Cycle 33 Documentation): https://odesi.ca/en/details?id=/odesi/doi__10-5683_SP3_U1AYY0.xml
- Course slides (about weighting formula)
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 09 February 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [O] Create a branch called `assignment-2`.
- [O] Ensure that the repository is public.
- [O] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [O] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
