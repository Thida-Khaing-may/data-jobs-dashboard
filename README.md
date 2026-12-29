# Data Jobs Dashboard

**Which data job is right for you?** This Power BI report compares 10 data roles using 479,000 real job postings from 2024.

![Main dashboard](images/dashboard.png)

📥 **Try it yourself:** download [`Data_Jobs_Dashboard.pbix`](Data_Jobs_Dashboard.pbix) and open it in Power BI Desktop (free, Windows only).

## Why I made this

Job seekers often have to check many websites to compare roles. This report answers three questions in one place:

1. Which data jobs are most in demand?
2. How much do they pay?
3. What is each role like?

## What I found

| Question | Answer |
|---|---|
| Most job postings | **Data Engineer**, about 129,000 |
| Highest median yearly salary | **Senior Data Scientist**, $155,500 |
| Busiest month | **February**, about 55,000 postings |
| Quietest month | **November**, about 14,000 postings |

Degree mentions also differ a lot by role. About 47% of Data Engineer postings did not mention a degree, compared with about 7% for Data Scientist.

## Look closer at one role

Choose a job title and open its detail page to see salary range, remote work, degree mentions, health insurance, locations and job types.

![Job title detail page](images/drill_through.png)

**Example: Data Analyst**

1. Click **Data Analyst** in the bar chart.
2. Hold **Ctrl** and click **Drill through to job title**.
3. You will see a median salary of $90,000 a year, about 10% remote jobs, and about 39% with no degree mentioned.

## What I used

- **Power BI Desktop** to build the report
- **Charts:** cards, line, bar, scatter, matrix, gauge, donut, treemap and map
- **Interactive features:** dropdown filter, drill through and buttons
- **DAX:** a star rating for salary, made with Quick measure

## What I learned

This was my first Power BI project. I started with no Power BI experience.

- **Drill through:** I learned how to open a detail page for one job title. I added `job_title_short` to the Drill through box on the second page. When I choose Data Engineer on the dashboard, the second page shows only Data Engineer data.
- **One page for every role:** The same detail page works for all 10 job titles, so I did not need to build 10 separate pages.
- **Back button:** Power BI adds a back arrow when a page has a drill through field. Its action type is **Back**, so it returns the reader to the page they came from.
- **Median or average:** A few very high salaries pull the average up, so I used the median. The average yearly salary is about $120,600, but the median is about $113,000.
- **Design:** Grouping charts in boxes and using few colors makes a report easier to read.

## About the data

- 478,895 job postings from 2024, from about 160 countries
- Only about 20,000 postings include a yearly salary and about 10,000 include an hourly salary, so the salary results describe a smaller group
- The star rating runs from $75,000 (lowest) to $150,000 (highest), a scale used in the course

## Credits

I built this project while following Luke Barousse's free course, [Power BI for Data Analytics](https://www.youtube.com/watch?v=FwjaHCVNBWA). The dataset and the original dashboard design come from that course.
