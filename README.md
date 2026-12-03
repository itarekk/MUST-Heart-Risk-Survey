# MUST Heart Risk Survey Dashboard

An interactive Power BI dashboard exploring self-reported heart problems and everyday habits among students and staff at Misr University for Science and Technology (MUST).

## About the data

- The survey started with 729 raw responses. 36 invalid test entries and duplicate submissions were removed, leaving 693 responses in the model.
- All answers are self-reported, including the heart-problem question (yes/no). This is not a medical diagnosis.
- Topics covered: sleep, exercise, daily steps, fluid and salt intake, energy drinks, smoking attitudes, dental checkups, blood-pressure monitoring, and family medical history.

## Data model

Star schema: one fact table (`DATA TEST`, 693 rows) and four dimension tables (`Dim_Gender`, `Dim_Job`, `Dim_Smoking`, `Dim_Steps`), joined many-to-one on `ID` with single-direction filters. A derived column, `Heart_Risk_Level`, classifies each respondent as Low, Medium or High risk. See [Data_Model.md](Data_Model.md).

## DAX measures

18 measures, including total respondents, heart cases, Heart Disease % (self-reported), high-risk %, no-exercise %, family-history %, low-sleep %, averages, and HTML measures for the custom KPI cards. See [DAX_Measures.md](DAX_Measures.md).

## Dashboard pages

1. [Cover](images/01-cover.jpg)
2. [Headline findings](images/02-findings.jpg)
3. [KPIs, exercise and age](images/03-kpis.jpg)
4. [Sleep by energy-drink intake](images/04-sleep-energy.jpg)
5. [Blood pressure, smoking belief, steps and water](images/05-habits.jpg)

![Dashboard KPIs](images/03-kpis.jpg)

The first KPI card is labelled "Heart Disease %". It is based on the self-reported "do you have a heart problem?" question.

## What's in this repo

- README (this file)
- DAX_Measures.md
- Data_Model.md
- Dashboard page images (JPG), aggregate views only

No survey data is published: no respondent-level rows, no data files and no Power BI file. Respondents include students and staff, and some may be under 18, so the dataset stays private.

## Tools

Power BI (Power Query, DAX), HTML Content visual for the KPI cards.

## Key findings

- Family history of heart disease and daily energy-drink consumption showed the clearest associations with self-reported heart problems.
- The group drinking 3 or more energy drinks a day is small (24 respondents), so treat that result with caution.
- These are associations in one sample, not proof of cause.

## Limitations

- Self-reported answers from a single university community. Results describe this sample only and do not generalize.
- Some groups are small, so their percentages are unstable.
