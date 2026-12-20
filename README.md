# 📺 BrightTV – Viewership and Subscriber Analysis

## Project Overview

This project focuses on analysing subscriber profiles and television viewing behaviour for BrightTV, a fictional television broadcasting company.

BrightTV's CEO wants to grow the company's subscriber base during the financial year. The Customer Value Management (CVM) team requires insights into existing subscribers, their viewing habits and the factors associated with consumption to support this objective.

Using SQL and data visualisation, I explored subscriber demographics, geographical distribution, viewing patterns, channel performance and viewing duration.

The aim was to transform raw subscriber and viewing data into meaningful business insights that could help management improve audience engagement, content planning and subscriber acquisition strategies.

## Business Objectives

The analysis was guided by four main business questions:

1. What are the characteristics of BrightTV's subscriber base, and what viewing trends can be identified?
2. What factors are associated with television consumption?
3. What content could BrightTV introduce or promote on days with lower viewing activity?
4. What initiatives could help BrightTV attract new subscribers and grow its subscriber base?

## Dataset Overview

The project uses two related datasets:

### 1. User Profiles

Contains information about BrightTV subscribers.

Important columns include:

- `UserID` – Subscriber identifier.
- `Gender` – Subscriber gender.
- `Race` – Recorded ethnicity classification.
- `Province` – Subscriber geographical location.
- `Age` – Subscriber age.
- `Email` – Email information.
- `Social Media Handle` – Social media information.

### 2. Viewership

Contains individual television viewing sessions.

Important columns include:

- `UserID0` and `userid4` – Alternative subscriber identifiers.
- `RecordDate2` – Recorded viewing timestamp.
- `Channel2` – Television channel watched.
- `Duration 2` – Duration of the viewing session.

### Dataset Summary

| Metric | Result |
|---|---:|
| Viewing records | 10,000 |
| Unique subscribers | 4,386 |
| Total watch time | 1,523 hours |
| Average session duration | 9.14 minutes |
| Distinct TV channels | 17 |
| Recorded regions | 10 |

**Reporting period:** January–April 2016.

Each viewership record represents an individual viewing session. A subscriber can therefore have multiple viewing records.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Databricks | Data processing and SQL analysis |
| SQL | Data cleaning, transformation and analytical queries |
| Microsoft Excel | Pivot tables, calculations and dashboard development |
| Looker Studio | Interactive data visualisation |
| Lovable | Development of an interactive subscriber analytics dashboard |
| GitHub | Project documentation and version control |

## Analytical Process

### 1. Data Inspection

I started by exploring both source tables to understand their structure, available columns and data quality.

The inspection included:

- Checking the total number of records.
- Identifying distinct subscriber identifiers.
- Checking for duplicate UserIDs.
- Investigating missing values.
- Reviewing inconsistent demographic classifications.
- Inspecting date, time and viewing-duration fields.

### 2. Data Cleaning and Transformation

SQL was used to standardise and prepare the datasets for analysis.

Important transformations included:

- Standardising gender classifications.
- Grouping missing and inconsistent ethnicity values under an unknown classification.
- Standardising province classifications.
- Creating age groups.
- Combining alternative subscriber identifiers using `COALESCE`.
- Converting viewing timestamps from UTC to South African Standard Time.
- Extracting year, month, date, day name and hour information.
- Converting viewing duration into hours, minutes and seconds.
- Creating viewing periods and screen-time categories.
- Standardising inconsistent TV channel names.

### 3. Data Integration

Common Table Expressions (CTEs) were used to organise the transformation process into manageable steps.

The subscriber profile and viewership datasets were combined using a `LEFT JOIN` based on the subscriber identifier.

The resulting analytical dataset brought together subscriber characteristics and viewing-session information, allowing the analysis to investigate viewing behaviour across different subscriber groups.

### 4. Exploratory and Business Analysis

The analysis investigated several areas:

**Subscriber analysis**
- Subscriber distribution by age group.
- Gender distribution.
- Geographical distribution by province.
- Subscriber demographics.

**Viewing behaviour**
- Total viewing hours.
- Viewing activity by month.
- Viewing activity by day of the week.
- Weekday versus weekend consumption.
- Viewing behaviour by time of day.
- Average session duration.

**Channel performance**
- Total watch hours by TV channel.
- Most and least watched channels.
- Channel performance across different days.
- Channel consumption across different viewing periods.

**Factors associated with consumption**
- Average viewing duration by age group.
- Average viewing duration by region.
- Viewing patterns across different age groups and time periods.
- Low, medium and high session-duration classifications.

## Key Findings

### 1. Subscriber Profile

The analysis identified 4,386 unique subscribers.

Young adults represented the largest age group:

- Young adults: 2,521 subscribers (57.48%).
- Adults: 1,346 subscribers.

Gauteng had the largest subscriber base, with 1,607 subscribers, followed by Western Cape with 770 subscribers.

The subscriber base was predominantly male, accounting for approximately 84.9% of recorded subscribers.

These findings provide an overview of the existing audience and opportunities to investigate broader audience engagement.

### 2. Viewing Trends

The analysis recorded approximately 1,523 total viewing hours.

Average viewing duration was approximately 9.14 minutes per session.

Monthly viewing activity increased from January to March:

| Month | Total watch hours |
|---|---:|
| January | 291.17 |
| February | 392.90 |
| March | 838.76 |
| April | 0.16 |

April's exceptionally low figure requires further investigation because the available records may represent an incomplete reporting period.

### 3. Viewing Activity by Day

Saturday recorded the highest total viewing activity at approximately 296.02 hours.

Monday recorded the lowest at approximately 114.90 hours.

This suggests an opportunity for BrightTV to investigate programming and engagement initiatives on lower-consumption days.

### 4. Viewing Activity by Time of Day

| Viewing period | Total watch hours |
|---|---:|
| Midnight | 86.61 |
| Morning | 322.00 |
| Afternoon | 546.87 |
| Evening | 567.52 |

Evening was the strongest viewing period, followed by afternoon.

This information can support content scheduling and advertising decisions.

### 5. Channel Performance

The highest-performing channels by total viewing hours were:

| TV Channel | Total watch hours |
|---|---:|
| ICC Cricket World Cup 2011 | 412.13 |
| Live Events | 318.49 |
| Channel O | 192.76 |
| Trace TV | 191.92 |
| SuperSport Blitz | 90.68 |

The results indicate strong viewing activity around sports and live-event content.

### 6. Factors Associated with Consumption

The analysis identified differences in average viewing duration across age groups and regions.

Kids recorded the highest average session duration at approximately 12.81 minutes, while the youth group recorded the lowest at approximately 5.64 minutes.

At regional level, Free State recorded the highest average viewing duration at approximately 10.77 minutes.

These differences provide opportunities for further audience research and content planning.

## Business Recommendations

Based on the findings, the following recommendations were developed:

1. **Improve content scheduling:** Consider introducing attractive programming on Mondays, when recorded viewing activity is lowest.
2. **Leverage popular content:** Use sports, live events, music and entertainment programming to attract and engage audiences.
3. **Strengthen audience engagement:** Develop content recommendations and promotional campaigns based on observed viewing preferences.
4. **Broaden audience appeal:** Investigate opportunities to diversify the content offering and attract a wider range of viewers.
5. **Support geographical growth:** Explore subscriber acquisition opportunities in regions with smaller existing subscriber bases.
6. **Improve retention:** Use personalised communication and programme promotions to encourage subscribers to remain active.
7. **Monitor performance:** Track viewing frequency, session duration, subscriber acquisition and retention to evaluate future initiatives.

These recommendations are proposed actions based on observed viewing patterns. Their effectiveness would need to be evaluated using additional campaign and subscription data.

## Project Deliverables

The repository includes the following project materials:

- SQL analysis script.
- BrightTV Excel dashboard and pivot analysis.
- BrightTV Looker Studio dashboard screenshots.
- BrightTV interactive dashboard views.
- Project presentation.
- README documentation.

## Skills Demonstrated

This project demonstrates practical experience in:

- SQL data inspection and cleaning.
- Common Table Expressions (CTEs).
- SQL CASE statements.
- Data integration using LEFT JOIN.
- Handling missing and inconsistent values.
- Date and timestamp transformations.
- Time-zone conversion.
- Data aggregation and analytical queries.
- Subscriber and audience analysis.
- Business intelligence and dashboard development.
- Data storytelling and business recommendations.

## Limitations and Further Investigation

A few limitations should be considered when interpreting the results:

- The dataset covers January to April 2016 and does not provide a full-year view.
- April records extremely low viewing activity and require validation.
- The data does not include actual subscription acquisition, cancellation or retention outcomes.
- Viewing behaviour shows associations but does not establish the causes of consumption.
- Further data on campaigns, subscriptions and content schedules would help evaluate the effectiveness of future recommendations.

## Conclusion

This project demonstrates how SQL and data visualisation can be used to understand subscriber profiles and television viewing behaviour.

By combining subscriber information with individual viewing sessions, I was able to investigate audience characteristics, identify consumption patterns and evaluate channel performance.

The findings provide BrightTV with a starting point for improving content planning, strengthening subscriber engagement and identifying opportunities for future subscriber growth.

---

**Project:** BrightTV Viewership and Subscriber Analysis

**Role:** Data Analytics Portfolio Project

**Technologies:** SQL | Databricks | Microsoft Excel | Looker Studio | Lovable
