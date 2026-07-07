# Netflix Content Analysis

## Overview
An exploratory data analysis of Netflix's movie and TV show catalog, using a public 
dataset of ~8,800 titles. This project focuses on data cleaning, handling missing and 
multi-value fields, and extracting business-relevant insights through visualization.

## Dataset
Netflix Movies and TV Shows dataset from Kaggle (~8,800 titles, 12 columns including 
type, country, release year, rating, and date added).
Source: https://www.kaggle.com/datasets/shivamb/netflix-shows

## Tools Used
Python, Pandas, Matplotlib, Google Colab

## Key Steps
- Cleaned missing data: filled high-missing columns (director, cast, country) with 
  "Unknown" instead of dropping rows; dropped rows only where very few values were missing
- Handled multi-value fields (e.g., shows with multiple countries) using split and explode
- Converted text dates into proper date format to analyze trends over time

## Key Insights
1. **Content Type:** Movies make up ~70% of the catalog (6,126) vs TV Shows (2,664)
2. **Top Countries:** The United States (3,680) and India (1,046) lead content production, 
   followed by the UK, Canada, and France
3. **Growth Trend:** Content additions grew rapidly from 2016–2019 (peaking at 1,999 titles 
   in 2019), with a decline in 2020, likely due to COVID-19 production delays

## Files
- `Netflix_Data_Analysis.ipynb` — full analysis notebook with code, charts, and insights
