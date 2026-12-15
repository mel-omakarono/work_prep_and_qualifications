
# Work-related projects


## Project 1: HR Attrition Dashboard (Power BI)

An interactive Power BI dashboard exploring employee attrition in the IBM HR Analytics Employee Attrition & Performance dataset (a fictional sample of 1,470 employees).

### Why I built it
I am exploring how Power BI can help me in my career through public dataset manipulation and visualisation. I am learning how to clean data, write measures, and turn the results into useful information for potential business needs. I have already worked with data visualisation in python as well, however, Power BI is a required tool in most businesses today and can be an asset in my CV. 

### What the dashboard shows
- Headcount, attrition count and attrition rate (237 of 1,470 employees, 16.1%)
- Attrition rate by department, job role, age group and overtime
- Slicers for department, job role and gender

### Main findings
- **Sales Representatives** have the highest attrition by role: 39.8% (83 employees), more than double the overall rate.
- **Overtime** shows the biggest gap: 30.5% for employees working overtime (416) vs 10.4% for those who don't (1,054).
- **Employees under 30** have the highest attrition by age group.
- The Sales department's rate (20.6%) is only slightly above average, so the problem is concentrated in one role rather than the whole department.

### Limitations
- This is a fictional dataset with no dates, so it cannot show trends, hires or departures over time.
- Small groups give unstable rates. Human Resources shows 19% but has only 63 employees.
- The charts show associations, not causes.

### How I built it
- I loaded the CSV in Power BI Desktop and fixed the header row and data types in Power Query
- i created an age band column with a DAX formula
- I wrote three measures:
  - `Headcount = COUNTROWS(HR)`
  - `Attrition Count = CALCULATE(COUNTROWS(HR), HR[Attrition] = "Yes")`
  - `Attrition Rate = DIVIDE([Attrition Count], [Headcount])`
- I built the visuals and slicers in Report view

I used AI assistance for guidance while learning and composing the DAX queries. The analysis and checks of the results are my own.

### Files
- `hr_tables.pbix`: the Power BI file
- `dashboard.png`: screenshot of the report page
- Dataset: [Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)
