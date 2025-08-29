# Zomato Data Cleaning Project

## Overview
This repository contains the code and cleaned dataset for a data cleaning project performed on a raw Zomato restaurant dataset. The goal of this project was to clean and preprocess the data to make it suitable for further analysis or machine learning tasks. The cleaning process involved handling missing values, standardizing columns, and removing irrelevant information.

## Dataset
The original dataset, `zomato.csv`, was sourced from kaggle (https://www.kaggle.com/datasets/rishikeshkonapure/zomato)

The cleaned dataset, `Cleaned_Zomato.csv`, is the result of the data cleaning procedure.

## Data Cleaning Process
The data cleaning and preprocessing steps are detailed in the `Notebook.ipynb` file. The key steps performed were:
*  **Column Removal**: Several columns that were not required for the analysis were dropped from the dataset, including `'url'`, `'address'`, `'phone'`, `'reviews_list'`, `'menu_item'`, `'listed_in(type)'`, and `'listed_in(city)'`.
*  **Feature Transformation**: The `'Rate'` column, originally a string (e.g., '4.1 out of 5') , was converted to a numerical data type for quantitative analysis.
* **Data Standardization**: The `'Approx_cost(for two people)'` column was cleaned to remove non-numeric characters and converted to an integer data type for proper numerical analysis.

## Repository Contents
* `Rawdata/`: Contains the original CSV file.
* `ProcessedData/`: Contains the cleaned CSV file.
* `notebook/`: Contains the Jupyter Notebook that details the data cleaning process.

## How to Use
1.  Clone this repository to your local machine.
2.  Navigate to the `notebook/` directory and open `Notebook.ipynb` to view the data cleaning steps.
3.  The `data/processed/` directory contains the final cleaned dataset, `Cleaned_Zomato.csv`, ready for use in other projects.