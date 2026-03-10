# PAN Data Validator

A Python-based data validation tool that cleans and validates PAN (Permanent Account Number) data from CSV files using pandas and regex.

## Overview

This project processes a dataset containing PAN numbers and performs data cleaning, validation, and summary reporting. It is designed to demonstrate basic data preprocessing and validation techniques commonly used in data science and data engineering workflows.

The validator checks whether PAN numbers follow the standard format and produces a summary of valid and invalid records.

## Features

- Data cleaning using pandas
- PAN format validation using regular expressions
- Removal of duplicate records
- Handling of missing values
- Automatic summary report generation
- Export of cleaned and validated dataset

## PAN Format

A valid PAN follows the structure:

AAAAA9999A

Where:

- First 5 characters are uppercase letters
- Next 4 characters are digits
- Last character is an uppercase letter

Example:

ABCDE1234F

## Technologies Used

- Python
- pandas
- Regular Expressions (re)

## Project Structure

pan-data-validator  
│  
├── data/  
│   └── pan-data.csv  
│  
├── validator.py  
│  
└── README.md  

## How It Works

1. Load PAN dataset from a CSV file
2. Clean the data
   - Convert PAN values to uppercase
   - Remove whitespace
   - Remove missing values
   - Remove duplicate records
3. Validate PAN numbers using regex
4. Label each record as Valid or Invalid
5. Generate a summary report

## Example Output

Validated Data:

PAN         Status  
AKQSE5590A  Valid  
6630850879  Invalid  
ABCDE1234F  Valid  

Summary:

Total Records: 10000  
Valid PAN: 7000  
Invalid PAN: 3000  

## Running the Project

Install dependencies:

pip install pandas

Run the validator:

python validator.py

## Learning Objectives

This project demonstrates:

- Data cleaning techniques using pandas
- Regex-based data validation
- Building a simple data quality pipeline
- Generating automated reports

## Future Improvements

Possible enhancements include:

- Advanced PAN validation rules
- Data visualization for validation statistics
- Command line interface for custom datasets
- Integration with larger ETL pipelines
- Automated dataset generation for testing

## License

This project is for educational and learning purposes.
