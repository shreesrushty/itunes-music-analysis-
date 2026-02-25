# itunes-music-analysis-
This project demonstrates strong SQL fundamentals, data cleaning, relational database understanding, and business analysis skills.

**🎵 Music Store Data Analysis using SQL**

**📌 Project Overview**

This project is an end-to-end SQL data analysis project performed on a Music Store (iTunes-style) relational database using PostgreSQL.

The objective of this project is to analyze customer behavior, sales performance, music trends, and revenue generation using SQL queries and relational database concepts.


**This project includes:**

Database schema analysis

ER Diagram creation

Data cleaning and validation

Exploratory Data Analysis (EDA)

Business-level query solving

Meaningful insights extraction


**🛠 Tools & Technologies Used**

PostgreSQL

pgAdmin 4

SQL (Structured Query Language)

MS Word (Documentation)

ER Diagram Tool (pgAdmin ERD Tool)


**🗂 Database Description**

The database contains the following main tables:

Customer

Invoice

InvoiceLine

Track

Album

Artist

Genre

Employee

Playlist

PlaylistTrack

MediaType

The database represents a digital music store similar to Apple iTunes.


**🧹 Data Cleaning Process**

The following data cleaning steps were performed:

Checked data types using information_schema

Converted birthdate and hire_date from TEXT to DATE using ALTER command

Checked for NULL values

Checked for duplicate records

Verified data consistency

**Result:**

✔ No missing values found
✔ No duplicate records found
✔ Data types corrected and standardized


**📊 Exploratory Data Analysis (EDA)**

1️⃣ Total Customers

There are 59 customers in the database.

2️⃣ Total Employees

There are 9 employees working in the company.

3️⃣ Total Revenue

The total revenue generated is 4709.43.

4️⃣ Total Invoices

A total of 614 invoices were generated.

5️⃣ Total Tracks

There are 3503 tracks available in the store.

6️⃣ Total Genres

There are 25 different music genres available.


**📈 Business Analysis Performed**

The following business questions were solved using SQL JOIN operations (only JOIN, no merging of data):

Top spending customers

Most popular music genre

Country generating highest revenue

Rock music listeners email extraction

Best-selling artist

Revenue by country

Revenue by genre

Employee-customer relationship analysis

Invoice trends

Track purchase analysis

Total 15 business-level queries were solved.



**🔗 ER Diagram**

An Entity Relationship Diagram (ERD) was created to understand table relationships.

Key Relationships:

One Customer → Many Invoices

One Invoice → Many InvoiceLines

One Track → One Genre

One Album → Many Tracks

One Artist → Many Albums

One Employee → Many Customers

Cardinality notation used: Crow’s Foot Notation


**💡 Key Insights**

Rock genre has the highest number of listeners.

A small number of customers contribute significantly to total revenue.

Certain countries generate higher revenue compared to others.

Customer support representatives are assigned to multiple customers.

Revenue distribution is uneven across genres.


**📌 Key SQL Concepts Used**

SELECT

WHERE

GROUP BY

ORDER BY

JOIN (INNER JOIN, LEFT JOIN)

COUNT()

SUM()

ROUND()

LIMIT

ALTER TABLE

Data Type Conversion


**🎯 Project Outcome**

This project demonstrates:

Strong understanding of relational databases

Ability to clean and validate structured data

Writing optimized SQL queries

Performing deep business analysis

Extracting meaningful insights from raw data


**📂 Files Included**

SQL Query File (.sql)

ER Diagram (Image/PDF)

Project Documentation (Word/PDF)

README.md


**🚀 Future Improvements**

Create dashboards using Power BI or Tableau

Perform advanced analytics (RFM Analysis)

Optimize queries for performance

Create stored procedures
