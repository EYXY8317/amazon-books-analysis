# Amazon Bestselling Books Analysis (2009–2019)

## Overview
An exploratory data analysis project examining 550 Amazon
bestseller records from 2009 to 2019 using Python and SQL.

## Technologies
- Python
- Pandas
- Matplotlib
- SQLite
- Jupyter Notebook

## Key Findings
- Non-fiction accounts for 56.4% of bestseller records.
- Fiction has a slightly higher average user rating.
- Non-fiction has a higher average price.
- Price and user rating have a weak negative correlation
  of approximately -0.133.
- Average bestseller prices declined overall between
  2009 and 2019.
- Jeff Kinney had the most bestseller appearances (12).

## Dataset
[Amazon Top 50 Bestselling Books 2009–2019](https://www.kaggle.com/datasets/sootersaalu/amazon-top-50-bestselling-books-2009-2019)

## Getting Started

1. Clone this repository.
2. Create a Python virtual environment.
3. Install dependencies using `pip install -r requirements.txt`.
4. Download the dataset from Kaggle.
5. Create a `data` folder and place `bestsellers with categories.csv` inside it.
6. Open `analysis.ipynb` in VS Code.
7. Select your Python environment and run all cells.

Developed using Python 3.14.7.

## Limitations
- The dataset covers bestseller records, not the entire book market.
- Actual sales quantities are unavailable.
- Repeated titles can represent appearances in different years.
- Zero-price records require further validation.
- Correlation does not imply causation.

## Author
Ethan Yap — Applied AI undergraduate at Multimedia University.
