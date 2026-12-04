# Educational Platform – Project Documentation

This project focuses on preparing and cleaning the data for the **Educational Platform** analysis.

---

## Dashboard Preview

### 1. Learning & Enrollment Overview

![Learning and Enrollment Overview](images/01_learning_enrollment_overview.jpg)

### 2. Instructor & Reviews Analysis

![Instructor and Reviews Analysis](images/02_instructor_reviews_analysis.jpg)

### 3. Revenue Analysis

![Revenue Analysis](images/03_revenue_analysis.jpg)

### 4. Student Acquisition & Growth

![Student Acquisition and Growth](images/04_student_acquisition_growth.jpg)

---

## Raw Data Details

The project contains the following tables:

| Table | Rows | Columns |
|---|---:|---:|
| Students | 2,932 | 9 |
| Courses | 50 | 14 |
| Instructors | 22 | 6 |
| Enrollment | 5,714 | 10 |
| Payment | 5,628 | 14 |
| Subscription | 334 | 7 |
| Learning Activity | 51,494 | 9 |
| Course Review | 1,445 | 8 |

---

## Data Cleaning Steps

### 1. Students Table

**Rows:** 2,932  
**Columns:** 9

- Remove 4 null rows as duplicates.
- Change data types for the whole table.
- **Registration Date Column:** Different date data types were edited by changing the type using locale.
- **Gender Column:** Different forms of data (e.g., Female, female, F, Male, MALE) were edited using Replace Values, then Trim and Capitalize Each Word. Empty (null) rows were also removed.
- **Age Group Column:** Empty (null) rows were removed.
- **City Column:** Different forms of data (e.g., Cairo, CAIRO) were edited using Trim and Capitalize Each Word.
- **Country Column:** Different forms of data (e.g., UAE, United Arab Emirates) were edited using Replace Values.

### 2. Courses Table

**Rows:** 50  
**Columns:** 14

- Change data types for the whole table.
- **Category Column:** Different forms of data (e.g., data science & ai, Data Science & Ai) were edited using Trim and Capitalize Each Word.

### 3. Instructors Table

**Rows:** 22  
**Columns:** 6

- Change data types for the whole table.
- **Instructor Name Column:** Uppercase names, names with different capitalization, and extra spaces were edited using Trim and Capitalize Each Word.

### 4. Enrollment Table

**Rows:** 5,714  
**Columns:** 10

- Change data types for the whole table.
- **Enrollment Status Column:** Different forms of data (e.g., Dropped, DROPPED) were edited using Trim and Capitalize Each Word.
- **Final Score Column:** Different forms of data (e.g., score 85/100) were edited by splitting the column by delimiter and removing the new column.
- **Progress Percentage Column:** Some values were greater than 1. This was solved by duplicating the column, dividing the new column by 100, and then adding a conditional column to become the main Progress % column.
- **Last Activity Date Column:** Empty (null) rows were removed.

### 5. Payment Table

**Rows:** 5,628  
**Columns:** 14

- Change data types for the whole table.
- Remove duplicates from the table.
- **Payment Date Column:** Different date data types were edited by changing the type using locale.
- **Payment Method Column:** Different forms of data (e.g., credit card, CREDIT CARD) were edited using Trim and Capitalize Each Word.
- **Payment ID and Student ID Columns:** Empty (null) rows were removed.
- **Discount Amount Column:** Different forms of data (e.g., USD and `$` added to numbers) were edited by splitting the column, removing the new column, and changing the data type to Decimal Number.

### 6. Subscription Table

**Rows:** 334  
**Columns:** 7

- Change data types for the whole table.

### 7. Learning Activity Table

**Rows:** 51,494  
**Columns:** 9

- Change data types for the whole table.
- **Session Duration Minutes Column:** Different forms of data (e.g., `min` added to numbers) were edited by extracting values before the space delimiter.

### 8. Course Review Table

**Rows:** 1,445  
**Columns:** 8

- Change data types for the whole table.
- **Rating Column:** Different forms of data (e.g., `stars` added to numbers) were edited by extracting values before the space delimiter.

---

## About Me

I'm a **Junior Data Analyst** developing my skills in data cleaning, data analysis, and data visualization. I enjoy working with data and turning it into clear, useful insights.

**Tools and skills:** Power BI, Power Query, DAX, Excel, data cleaning, and data visualization.

---

*Thank you for visiting this project!*
