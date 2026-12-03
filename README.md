# Heart Risk Survey Dashboard

An interactive Power BI dashboard exploring self-reported heart problems and everyday habits among respondents at a university in Egypt.

## About the data

- The survey started with 729 raw responses. 36 invalid entries (for example errors in age and weight) were removed, leaving 693 responses in the model.
- Participants: respondents at one university in Egypt. No further breakdown by role is given.
- Ages: 88 of the 693 respondents are in the under-18 group, 587 are aged 18-24, 17 are aged 25-34 and 1 is aged 45-47.
- Consent: according to the author, all respondents consented to take part, including the under-18 group.
- All answers are self-reported, including the heart-problem question (yes/no). This is not a medical diagnosis.
- Topics covered: sleep, exercise, daily steps, fluid and salt intake, energy drinks, smoking attitudes, dental checkups, blood-pressure monitoring, and family medical history.

## Data model

Star schema: one fact table (`DATA TEST`, 693 rows) and four dimension tables (`Dim_Gender`, `Dim_Job`, `Dim_Smoking`, `Dim_Steps`), joined to the fact table on the `ID` column (`DATA TEST[ID]` to each dimension's `ID`) with single-direction filters. Each dimension table holds one row per respondent (a copy of the ID and one answer column), so the joins match one row to one row and counts are correct. This is a simple model, not a classic star schema with de-duplicated lookup tables. A derived column, `Heart_Risk_Level`, classifies each respondent as Low, Medium or High risk. See [Data_Model.md](Data_Model.md).

## DAX measures

17 measures, plus calculated columns, including total respondents, heart cases, Heart Disease % (self-reported), high-risk %, no-exercise %, family-history %, low-sleep %, averages, and HTML measures for the custom KPI cards. The Heart_Risk_Level column is an exploratory index, not a medical score. See [DAX_Measures.md](DAX_Measures.md).

## Dashboard pages

1. [Cover](images/01-cover.jpg)
2. [Headline findings](images/02-findings.jpg)
3. [KPIs, exercise and age](images/03-kpis.jpg)
4. [Sleep by energy-drink intake](images/04-sleep-energy.jpg)
5. [Blood pressure, smoking belief, steps and water](images/05-habits.jpg)

![Dashboard KPIs](images/03-kpis.jpg)

The first KPI card shows the self-reported heart-problem rate, based on the "do you have a heart problem?" question.

## What's in this repo

- README (this file)
- DAX_Measures.md
- Data_Model.md
- Data_Cleaning.md
- Dashboard page images (JPG), aggregate views only

No survey data is published: no respondent-level rows, no data files and no Power BI file. Respondents include students and staff; 88 of the 693 are in the under-18 age group, so the dataset stays private.

## Tools

Power BI (Power Query, DAX), HTML Content visual for the KPI cards.

## How to explore

- Dashboard screenshots: the aggregate page images listed above (`images` folder).
- Calculations: [DAX_Measures.md](DAX_Measures.md), and [Data_Cleaning.md](Data_Cleaning.md) for the cleaning steps.

## Key findings

- Family history of heart disease, high energy-drink intake and short sleep were each associated with higher self-reported heart-problem rates in this sample.
- Numbers behind it: 28 of 165 respondents with a family history of heart disease (17.0%) reported a heart problem, against 24 of 421 without (5.7%); 7 of 24 respondents drinking 3 or more energy drinks a day (29.2%) against 30 of 458 drinking none (6.6%); 18 of 114 sleeping less than 6 hours (15.8%) against 32 of 512 sleeping 6 to 8 hours (6.2%). The overall rate is 55 of 693 (7.9%).
- The group drinking 3 or more energy drinks a day is small (24 respondents), so treat any result for that group with caution.
- These are associations in one sample, not proof of cause.

## Limitations

- All answers are self-reported, including the heart-problem question. This is not a medical diagnosis.
- Associations only, not causation.
- One university sample. Results describe this sample only and do not generalise.
- Most respondents are aged 18-24.
- Some subgroups are small, so their percentages are unstable (for example 24 respondents drink 3 or more energy drinks per day).
- The risk level is an exploratory index, not a medical score.
