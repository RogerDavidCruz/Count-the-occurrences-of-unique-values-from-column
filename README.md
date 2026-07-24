# Guided Lab 386.3.7 – Counting Unique Values in Pandas

## Overview
This lab introduces the `value_counts()` method in Pandas to analyze the frequency of unique values within a DataFrame column. It demonstrates how to summarize categorical data, identify repeated values, detect missing data, and perform basic data quality checks.

## Objectives
- Count occurrences of unique values in a DataFrame column
- Analyze the distribution of categorical and numerical data
- Include missing values in frequency counts
- Identify frequently occurring values for data exploration

## Technologies Used
- Python 3
- Pandas
- Google Colab / Jupyter Notebook

## Methods & Concepts
- `pd.DataFrame()` – Create a DataFrame from Python data structures
- `value_counts()` – Count the frequency of unique values in a column
- `value_counts(dropna=False)` – Include missing values (`NaN`) in the frequency count for data quality analysis
- Boolean filtering (`Frequency[Frequency > 1]`) – Filter values based on their occurrence count to identify values that appear more than once
- `.index` – Retrieve the unique values from the filtered frequency results

## Topics Covered
- Frequency analysis of categorical data
- Counting unique values in a DataFrame column
- Identifying values that occur more than once
- Including missing values (`NaN`) in frequency counts
- Basic data quality and distribution analysis

## Dataset
- Sample datasets created using Python dictionaries and Pandas DataFrames

## Learning Outcome
By completing this lab, I gained hands-on experience using Pandas' `value_counts()` method to analyze data distributions, identify frequently occurring values, include missing values in frequency analysis, and perform basic exploratory data analysis (EDA).
