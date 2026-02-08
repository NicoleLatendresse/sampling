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

The number of your chosen topic: `1`

Describe the purpose of your survey:
``` 
The purpose of this survey is to assess which factors contribute most to employee job satifaction. It will assess multiple areas, including work-life balance, supervisor appreciation, pay, career growth, job security, and team culture. The goal is to assess which should be targeted in order to increase employee satisfaction.
```

Describe your target population, sampling frame, sampling units, and observational units:
```
Target population: All entry- and lower-level employees currently employed at the company (could potentially also include previous employees that have left within a certain time period, but I will only include current employees for my example. However, since we are including current employees, I think it would be critical that this survey is done anonymously, otherwise you risk not getting honest answers because employees might worry that it would affect their job security)
Sampling frame: This depends on whatever list HR is working off, maybe a list of all employee emails. 
Sampling units: Employees.
Overall sampling strategy: For this situation, I would use stratified random sampling, where employees are stratified by department. This could help to identify differences between departments.
```

Your 5-10 question survey:
```
For questions 1-6, please select between Strongly Disagree, Disagree, Neither Agree nor Disagree (Neutral), Agree, or Strongly Agree
1. I receive fair pay for my position.
2. My direct supervisor appreciates my contributions.
3. My position offers me good work-life balance.
4. I have opportunities for advancement.
5. I feel that my job is secure.
6. My team is friendly and supportive.
7. From the following list, please select the most top factor that impacts your job satisfaction: work-life balance, supervisor appreciation, pay, career growth, job security, or team culture

```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
1. Sample type: Two-stage sampling. First, stratified random sampling is conducted, stratified by province/census metropolitan area (CMA), to randomly select households. Then an individual within that household is randomly selected to complete the survey.
2. Sample size: 40,000 incitation letter to the electronic questionnaire were sent to selected households.
3. Target population: all persons 15 years of age and older living in the ten provinces of Canada. It excludes full-time (residing for more than six months) residents of institutions.
4. Sampling frame: landline and cellular telephone numbers from the Census and various administrative sources with Statistics Canada's dwelling frame.
5. Survey mode(s): Electronic questionnaire or CATI (computer assisted telephone interviewing)
6. Timeline: Conducted between 2018-09-04 to 2018-12-28
7. Response rate: 41.9%
8. Weights: Person weight, the basic weighting factor for analysis at the person level, and bootstrap weights, to account for sampling variability for all of the estimates produced
9. Data processing: SSPE set of generalized processing steps and utilities. Error detection was done through edits programmed into the CATI system.
10. Cleaning, imputation, etc: Verification was performed to identify and eliminate potential duplicate records and to drop non-response and out-of-scope records. Except in a few cases, all imputations were made using donor records selected through a score function.
11. Sources of error: 
Coverage errors - households without telephones were not covered by the frame.
Non-response error - including item, partial non-response and total non-response
Sampling error - from the sampling of the population vs a full census 
Measurement error - Interviewers may misunderstand instructions, respondents may make errors in answering questions, or the answers may be incorrectly entered into the EQ system
12. Limitations, known biases, etc: Errors occurring systematically will contribute to biases in the survey estimates, however, significant effort was made to minimize bias by using a well-tested questionnaire, a proven methodology, specialized interviewers and strict quality control.
13. Link to documentation and any additional sources used: https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234, https://borealisdata.ca/dataset.xhtml?persistentId=doi:10.5683/SP3/U1AYY0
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
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
