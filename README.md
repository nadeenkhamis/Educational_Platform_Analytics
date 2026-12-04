# Educational Platform Data Analytics & Power BI Project

## Project Overview

This project analyzes **Nexora Learning**, a fictional online education
platform headquartered in Cairo, Egypt. The goal is to turn three years
of operational, learning, financial, and marketing data into a clear
view of business performance and practical recommendations for
leadership.

The analysis covers **1 January 2023 to 31 December 2025**, with **31
December 2025** used as the snapshot date for status-based metrics. All
prices and payments are recorded in **USD**.

The project focuses on understanding the drivers and quality of growth,
evaluating revenue and refunds, measuring student engagement and course
completion, assessing course and instructor performance, and reviewing
student acquisition and satisfaction.

## Business Questions

The analysis is structured around ten management questions:

1.  **Student and enrollment growth:** How many new students register
    and how many course enrollments occur each month? Are they
    increasing or decreasing?
2.  **Course popularity:** Which courses and categories attract the most
    enrollments?
3.  **Course completion:** What percentage of enrollments are completed,
    and which courses have the highest and lowest completion rates?
4.  **Student performance:** What is the average final score, and how
    does it vary by course?
5.  **Attendance and engagement:** How many students attend learning
    sessions each month, and how many learning hours do they spend?
6.  **Instructor performance:** Which instructors lead in enrollments,
    average ratings, and completion rates?
7.  **Student satisfaction:** How satisfied are students, and which
    course categories receive the highest and lowest ratings?
8.  **Revenue performance:** How much revenue does the platform earn
    monthly and annually after refunds?
9.  **Revenue by course:** Which courses and categories generate the
    most net revenue?
10. **Student locations and acquisition sources:** Where are students
    located, and which marketing channels attract the most students?

## Dataset

The supplied Excel workbook contains the raw business data, supporting
definitions, and project guidance. Its main data tables are:

  ------------------------------------------------------------------------
  Table                 Description                   Rows in raw workbook
  --------------------- --------------------- ----------------------------
  Students              Student registrations                        2,932
                        and acquisition       
                        details               

  Courses               Course catalogue,                               50
                        pricing, type,        
                        status, and           
                        production cost       

  Instructors           Instructor details                              22
                        and revenue share     

  Enrollments           Student-course                               5,714
                        enrollment records    
                        and learning outcomes 

  Payments              Payment attempts,                            5,628
                        discounts, payment    
                        status, and refunds   

  Subscriptions         Nexora Plus                                    334
                        subscription records  

  Learning Activity     Learning sessions and                       51,494
                        activity events       

  Course Reviews        Student course                               1,445
                        ratings and written   
                        feedback              

  Marketing Campaigns   Campaign details and                            68
                        budgets               

  Marketing Performance Daily campaign-level                         5,360
                        marketing results     

  Marketing Channels    Marketing channel                                9
                        lookup and grouping   
  ------------------------------------------------------------------------

*Note: Row counts above are taken from the workbook's project brief. The
separate data-cleaning documentation records table counts at its own
cleaning stage; counts can therefore differ depending on whether they
refer to the raw workbook or the cleaned working data.*

## Data Cleaning and Preparation

Data preparation was documented and performed in Power Query. The
recorded transformations include:

-   Correcting data types across tables.
-   Standardizing inconsistent text formats, capitalization, and extra
    spaces.
-   Normalizing gender, city, country, course category, instructor name,
    enrollment status, and payment method values.
-   Converting registration and payment dates using locale-aware date
    parsing.
-   Removing duplicate records where identified.
-   Handling blank values in selected fields, including age group, last
    activity date, payment identifiers, and student identifiers.
-   Cleaning `FinalScore` values by extracting the numeric score from
    mixed text formats.
-   Standardizing `ProgressPercentage` values that were recorded on
    different scales.
-   Extracting numeric values from session-duration and course-rating
    fields.
-   Cleaning discount amounts that contained currency symbols or text.

The detailed table-by-table transformations are described in
**Educational Platform.docx**.

## Tools and Technologies

-   **Microsoft Excel** --- source workbook and raw data.
-   **Power Query** --- data cleaning and transformation.
-   **Microsoft Power BI** --- data modeling, DAX-based KPIs, and
    dashboard reporting.

## Dashboard Structure

The project workbook proposes a six-page Power BI management dashboard:

1.  **Overview** --- headline student, enrollment, completion,
    satisfaction, and revenue KPIs.
2.  **Students & Enrollment** --- student growth, geographic
    distribution, and acquisition channels.
3.  **Courses & Learning** --- course popularity, enrollment status,
    completion, and final scores.
4.  **Attendance & Engagement** --- active learners, learning sessions,
    and learning hours.
5.  **Instructors & Satisfaction** --- instructor performance, course
    ratings, and positive reviews.
6.  **Revenue** --- gross revenue, refunds, net revenue, revenue trends,
    and revenue by course/category.

The dashboard plan is designed to support drill-downs and filtering by
relevant dimensions such as year, month, country, category, course type,
instructor, and marketing channel.

## Key Performance Indicators

The KPI framework includes:

-   New Students and Total Students
-   Total Enrollments and Enrollment Growth
-   Completion Rate and Dropout Rate
-   Average Final Score
-   Active Learners, Learning Sessions, and Learning Hours
-   Average Rating, Number of Reviews, and Positive Review Percentage
-   Gross Revenue, Refund Amount, Net Revenue, and Revenue Growth
-   Revenue contribution by course and category

### Important calculation rules

-   **Completion Rate** = Completed enrollments / (Completed + Dropped +
    Refunded enrollments). In-progress enrollments are excluded from
    this denominator.
-   **Dropout Rate** = Dropped enrollments / (Completed + Dropped +
    Refunded enrollments).
-   **Learning Hours** = Total session duration in minutes / 60.
-   **Positive Reviews** = Reviews rated 4 or 5 / Total reviews.
-   **Gross Revenue** includes payment rows that are not marked as
    `Failed`.
-   **Net Revenue** = Gross Revenue − Refund Amount.
-   Failed payment attempts must be excluded from revenue KPIs.
-   Subscription payments do not have a course linked to them in the
    source data; they should be reported separately from course-level
    revenue unless an allocation method is explicitly defined.
-   Revenue is recognized using `PaymentDate` (cash basis), and
    subscription revenue is not spread across the subscription period.

## Executive Summary --- Key Findings

The supplied executive summary reports the following results for the
2023--2025 period:

  -----------------------------------------------------------------------
  Area                                Finding
  ----------------------------------- -----------------------------------
  Student growth                      2,700 registered students by the
                                      end of 2025. New registrations rose
                                      from 759 in 2023 to 930 in 2024 and
                                      1,011 in 2025, while the growth
                                      rate slowed.

  Enrollments                         5.37K total course enrollments.
                                      Annual enrollments increased from
                                      1.13K in 2023 to 1.18K in 2024 and
                                      2.36K in 2025.

  Revenue                             Net revenue reached 507.14K. Annual
                                      net revenue increased from 78.21K
                                      in 2023 to 174.25K in 2024 and
                                      254.68K in 2025, approximately
                                      46.16% growth over 2024.

  Refunds                             Total refunds were 38.02K,
                                      approximately 7% of gross revenue.

  Learning outcomes                   Overall completion rate was
                                      approximately 50.54%.

  Student satisfaction                Average course rating was
                                      approximately 4.0/5; around 73.4%
                                      of reviews were rated 4 or 5 stars.

  Course performance                  Data Analytics had the highest
                                      enrollment volume after category
                                      names were standardized. The Data
                                      Analyst Career Program generated
                                      the highest course-level net
                                      revenue, at approximately 103K.

  Acquisition                         Egypt was the largest student
                                      market, with 1,103 registered
                                      students. Paid Social was the
                                      largest acquisition channel by
                                      student count, with 858 students.
  -----------------------------------------------------------------------

### Recommendations in the supplied executive summary

1.  Improve course completion through progress reminders, structured
    learning plans, and additional student support.
2.  Review refund reasons, course descriptions, and learner expectations
    to reduce refunds.
3.  Prioritize strong-performing courses, including the Data Analyst
    Career Program, while monitoring completion and ratings.
4.  Focus acquisition efforts on high-performing markets and channels
    while monitoring both registration growth and the quality of
    acquired students.

## Repository Contents

The project materials supplied for this analysis are:

-   `02_Educational_Platform_Analytics_Project.xlsx` --- raw dataset,
    data dictionary, business questions, KPI definitions, data-model
    guidance, dashboard plan, and project deliverables.
-   `Educational Platform.docx` --- data-cleaning documentation.
-   `EDUCATIONAL PLATFORM EXECUTIVE SUMMARY.docx` --- executive summary
    and reported findings.

Add the Power BI report (`.pbix`), exported dashboard images, or any
supplementary analysis files to the repository when they are ready.

## Notes and Scope

-   Nexora Learning and its dataset are **fictional and created for
    training purposes**.
-   The analysis is limited to the tables and measures available in the
    supplied workbook.
-   Available cost information includes marketing spend, course
    production cost, and instructor revenue share. Other operating costs
    (such as salaries and hosting) are not provided; therefore, a full
    company profit calculation is outside the available data.
-   Acquisition performance should not be judged by student volume
    alone; cost and return measures are also relevant.
-   The figures in the Executive Summary are reproduced from the
    supplied summary document.

------------------------------------------------------------------------

**Project:** Educational Platform Analytics\
**Business:** Nexora Learning (fictional)\
**Analysis Period:** January 2023 -- December 2025\
**Primary Reporting Tool:** Microsoft Power BI
