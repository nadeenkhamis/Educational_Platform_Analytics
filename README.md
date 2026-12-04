# Nexora Learning | Educational Platform Analytics

<p align="center">
  <strong>End-to-end data cleaning, analysis, and interactive dashboard project</strong><br>
  <em>Turning educational platform data into actionable insights</em>
</p>

---

## Project Overview

This project analyzes the performance of **Nexora Learning**, an educational platform. It brings together data from students, courses, instructors, enrollments, payments, subscriptions, learning activities, and course reviews to provide a clear view of platform performance.

The Power BI report is organized into four dashboard pages:

1. Learning & Enrollment Overview
2. Instructor & Reviews Analysis
3. Revenue Analysis
4. Student Acquisition & Growth

## Dashboard Preview

### 1. Learning & Enrollment Overview

This page provides a high-level view of enrollment, learner activity, course popularity, and completion.

| Dashboard | Key information |
|---|---|
| <img src="images/01_learning_enrollment_overview.jpg" alt="Learning and enrollment overview dashboard" width="100%"> | - Total enrollments and active learners<br>- Completion rate and average final score<br>- Top 10 courses by enrollment<br>- Enrollment by category and status<br>- Learning hours by activity type<br>- Active learners by month |

### 2. Instructor & Reviews Analysis

This page focuses on instructor performance and learner feedback.

| Dashboard | Key information |
|---|---|
| <img src="images/02_instructor_reviews_analysis.jpg" alt="Instructor and reviews analysis dashboard" width="100%"> | - Total instructors and number of reviews<br>- Average rating and positive reviews<br>- Instructor performance by enrollment, rating, and completion rate<br>- Average rating by course category<br>- Review distribution by rating |

### 3. Revenue Analysis

This page summarizes the platform's financial performance and compares revenue across courses and categories.

| Dashboard | Key information |
|---|---|
| <img src="images/03_revenue_analysis.jpg" alt="Revenue analysis dashboard" width="100%"> | - Gross revenue, refunds, and net revenue<br>- Revenue growth percentage<br>- Top 10 courses by net revenue<br>- Net revenue by category<br>- Review distribution by rating<br>- Filters by year, category, and course |

### 4. Student Acquisition & Growth

This page explores student growth over time and the channels and countries contributing to enrollment.

| Dashboard | Key information |
|---|---|
| <img src="images/04_student_acquisition_growth.jpg" alt="Student acquisition and growth dashboard" width="100%"> | - Enrollment growth and revenue growth indicators<br>- Total enrollments and new students<br>- New students and total enrollment by month<br>- Students by country<br>- Students by acquisition channel<br>- Filters by year, acquisition channel, and country |

---

## Data Sources & Model

The project uses eight related tables:

| Table | Original rows | Columns |
|---|---:|---:|
| Students | 2,932 | 9 |
| Courses | 50 | 14 |
| Instructors | 22 | 6 |
| Enrollment | 5,714 | 10 |
| Payment | 5,628 | 14 |
| Subscription | 334 | 7 |
| Learning Activity | 51,494 | 9 |
| Course Review | 1,445 | 8 |

The tables cover student profiles, course details, instructors, enrollments, payments, subscriptions, learning activity, and course reviews.

## Data Cleaning & Preparation

Data preparation was performed in **Power Query** before building the report.

### Students
- Removed 4 duplicate/null rows.
- Corrected data types across the table.
- Standardized registration dates using **Change Type with Locale**.
- Standardized gender values by replacing inconsistent entries, trimming spaces, and applying proper capitalization.
- Removed empty values from Gender and Age Group.
- Standardized City text using Trim and Capitalize Each Word.
- Unified country naming conventions (for example, UAE and United Arab Emirates).

### Courses
- Corrected data types.
- Standardized Category text using Trim and Capitalize Each Word.

### Instructors
- Corrected data types.
- Standardized instructor names by trimming extra spaces and applying consistent capitalization.

### Enrollment
- Corrected data types.
- Standardized Enrollment Status text.
- Cleaned Final Score values by splitting the score from the `/100` text and removing the extra column.
- Corrected Progress Percentage values greater than 1 by dividing the affected values by 100 and using a conditional column.
- Removed rows with empty Last Activity Date values.

### Payment
- Corrected data types and removed duplicate records.
- Standardized Payment Date using Change Type with Locale.
- Standardized Payment Method text.
- Removed rows with missing Payment ID or Student ID.
- Cleaned Discount Amount values by removing currency text/symbols and converting the result to a decimal number.

### Subscription
- Corrected data types across the table.

### Learning Activity
- Corrected data types.
- Cleaned Session Duration Minutes by extracting the numeric value before the space delimiter.

### Course Review
- Corrected data types.
- Cleaned Rating values by extracting the numeric value before the space delimiter.

## Tools & Techniques

- **Power BI Desktop** — data modeling, measures, report development, and interactive dashboards.
- **Power Query** — data cleaning, transformation, and standardization.
- **DAX** — calculations and performance metrics.
- **Data visualization** — KPI cards, bar charts, line charts, and doughnut charts.
- **Interactive filtering** — slicers for exploring the report by relevant dimensions.

## Repository Contents

Once you add your project files, a suggested repository structure is:

```text
Nexora-Learning-Analytics/
│
├── README.md
├── images/
│   ├── 01_learning_enrollment_overview.jpg
│   ├── 02_instructor_reviews_analysis.jpg
│   ├── 03_revenue_analysis.jpg
│   └── 04_student_acquisition_growth.jpg
│
├── data/
│   └── [Add your dataset files here, if you intend to share them]
│
├── documentation/
│   └── Educational Platform.docx
│
└── report/
    └── [Add your Power BI .pbix file here]
```

> The folder names above are a suggested structure. Add your actual `.pbix`, dataset, and documentation files to the matching folders before publishing the repository. Make sure you have permission to share the data.

## About Me

I'm a **Junior Data Analyst** building practical projects to strengthen my data analysis and business intelligence skills. I enjoy cleaning and transforming data, exploring patterns, and presenting findings through clear, interactive dashboards.

**Tools and skills:** Power BI, Power Query, DAX, Excel, data cleaning, data analysis, and data visualization.

I'm continuously learning and looking forward to applying data analytics to real-world business problems.

---

<p align="center">
  <em>Thank you for visiting this project!</em>
</p>
