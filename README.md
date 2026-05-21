# Data Cleaning & Preparation using Python
This project focuses on cleaning and preparing the Global Superstore dataset using Python and Pandas as part of my Data Analyst Internship at SkillCraft Technology.

## Objective
The goal of this task was to:
- Identify missing values
- Handle null data
- Check duplicate records
- Convert data types
- Prepare a clean dataset for analysis

## Tools & Technologies
- Python
- Pandas
- Google Colab

## Dataset
- Global Superstore Dataset

## Data Cleaning Steps
- Loaded dataset using Pandas
- Analyzed dataset structure using `info()`, `shape`, and `describe()`
- Identified missing values using `isnull().sum()`
- Removed the `Postal Code` column due to excessive missing values
- Checked for duplicate records
- Converted `Order Date` and `Ship Date` into datetime format
- Exported the cleaned dataset into a new CSV file

## Output
- Cleaned_Global_Superstore.csv

## Skills Gained
- Data Cleaning
- Data Preprocessing
- Handling Missing Values
- Duplicate Detection
- Data Type Conversion
- Pandas Operations
