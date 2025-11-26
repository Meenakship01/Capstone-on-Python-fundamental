# Capstone-on-Python-fundamental
Working on Python Fundamental

📘 Capstone Project – Python Fundamentals

A complete data-processing and automation project built using Python, Pandas, and NumPy, demonstrating skills in data cleaning, transformation, merging, and business logic implementation inside a Jupyter Notebook.

🔍 Overview

This capstone project focuses on transforming three raw datasets—Employee, Seniority, and Project—into a structured, analyzed final dataset.
The project involves handling missing values, applying business rules, cleaning text fields, and generating a summary report.
All tasks (1–10) are completed inside a Jupyter Notebook (.ipynb) with output and comments on every line.

This repository demonstrates strong understanding of:

- Data cleaning

- Data transformation

- Conditional logic

- Automation in Python

- Multi-table joins

- Real-world business rule implementation

🚀 Key Features


✅ 1. Creation of Multiple DataFrames

Built Employee, Seniority, and Project DataFrames from raw records.

Saved each as separate CSV files for further tasks.

✅ 2. Handling Missing Values

Used a running-average algorithm (via a for loop) to fill missing project costs.

✅ 3. Name Processing

Split full names into First Name and Last Name.

Added titles (“Mr.”/“Mrs.”) and removed gender column as part of cleaning.

✅ 4. Data Integration

Merged all three datasets into one consolidated Final DataFrame.

✅ 5. Business Rule Logic

Added 5% bonus for completed projects.

Demoted employees with failed projects and deleted designations above level 4.

Promoted employees older than 29 years.

Filtered employees based on city text pattern (“contains ‘o’”).

✅ 6. Summary Report

Calculated total project cost per employee and exported as a new DataFrame (TotalProjCost).

✅ 7. Clean, Commented Jupyter Notebook

Every line of code includes comments.

Notebook saves intermediate outputs and CSVs.

🛠 Technologies Used
Technology	Purpose
Python 3.x	Main programming language
Pandas	DataFrames, merging, transformations
NumPy	Numerical operations, handling NaN
Jupyter Notebook	Interactive development & output display
CSV Files	Data storage and I/O
📁 Project Structure
📦 Capstone-Python-Fundamentals
│
├── employee.csv
├── seniority.csv
├── project.csv
├── project_filled.csv
├── Final.csv
├── TotalProjCost.csv
│
├── Capstone_Python_Fundamentals.ipynb   ← Main notebook (all tasks)
├── README.md                             ← Project documentation
└── requirements.txt (optional)

▶️ How to Run the Project
1. Clone the Repository
git clone https://github.com/yourusername/Capstone-Python-Fundamentals.git
cd Capstone-Python-Fundamentals

2. Install Dependencies
pip install pandas numpy

3. Run the Notebook

Open Jupyter Notebook:

jupyter notebook


Then open:

Capstone_Python_Fundamentals.ipynb

📝 Conclusion

This project demonstrates the application of core Python fundamentals, especially in:

Data processing

Cleaning and transformation

Real-world business logic

Automating workflows

Creating reproducible analytical pipelines
