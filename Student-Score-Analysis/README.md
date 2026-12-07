Student Score Analysis

My First Data Analysis Project

1. Project Overview

This project explores student performance using SQL.

2. Project Goals

Understand student exam performance

Analyze study hours

Compare private and public schools

Explore relationships between study time and exam scores

3. Tools & Skills

SQL

GitHub

Data Analysis

Python (Basic)

4. SQL Analysis

Average Exam Score

SELECT AVG(Exam_Score) AS Average_Score
FROM Student_ID;

Students by Study Hours

SELECT *
FROM Student_ID
ORDER BY Hours_Studied DESC;

School Type Analysis

SELECT School_Type, COUNT(*) AS Student_Count
FROM Student_ID
GROUP BY School_Type;

Study Hours and Exam Score Correlation

SELECT CORR(Hours_Studied, Exam_Score) AS Correlation
FROM Student_ID;

5. Learning Journey

I am learning SQL and developing my data analysis skills step by step.

6. Project Status

First Version – December 2026

Thank you for visiting my first project!
