## Zomato Data Analysis Project

Exploratory Data Analysis (EDA) of a Zomato restaurant dataset using Python.

## Project Overview

This project examines restaurant categories, customer votes, ratings, online ordering, table booking, and approximate cost for two people. Pandas is used to prepare and summarize the data, while Matplotlib and Seaborn are used to visualize patterns.

## Objectives

- Inspect the dataset structure and summary statistics.
- Prepare the rating and column names for analysis.
- Check for missing values and duplicate records.
- Compare restaurant types by votes, count, average rating, and estimated cost.
- Explore ratings against votes and online-ordering availability.

## Tools and Libraries

Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, Seaborn

## Dataset

The CSV file contains **148 records and 7 columns**.

| Field | Description |
|---|---|
| `Restaurant Name` | Restaurant name |
| `Online_Order` | Online order availability |
| `Book_Table` | Table booking availability |
| `Rate` | Rating in x/5 format |
| `Votes` | Number of customer votes |
| `Approx_Cost(For Two People)` | Approximate cost for two |
| `Listed_In(Type)` | Restaurant category |

## Data Cleaning

- Converted ratings from text (e.g., `4.1/5`) to numeric values.
- Converted column names to lowercase.
- Renamed `approx_cost(for two people)` to `approx_cost`.
- Checked data quality: no missing values and no fully duplicated rows.

## EDA Questions

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common in the dataset?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

## Key Findings

### Restaurant Types

| Type | Records | Total Votes | Average Rating | Average Cost for Two |
|---|---:|---:|---:|---:|
| Dining | 110 | 20,363 | 3.57 | 357.27 |
| Cafes | 23 | 6,434 | 3.77 | 545.65 |
| Other | 8 | 9,367 | 3.91 | 668.75 |
| Buffet | 7 | 3,028 | 3.84 | 671.43 |

- **Dining** is the most common type (74.3% of records) and has the most total votes.
- **Other** has the highest average rating, though it includes only 8 records.
- **Buffet** has the highest average cost for two.

### Ratings and Votes

- Ratings range from 2.6 to 4.6, with a mean of 3.63, median of 3.7, and mode of 3.8.
- Ratings and votes show a moderate positive correlation (r ≈ 0.49). This does not imply causation.
- Empire Restaurant has the highest vote count (4,884), followed by Meghana Foods (4,401). Onesta appears twice among the top five records.

### Online Ordering and Table Booking

- Records with online ordering have a higher average rating (3.86, median 3.9) than those without it (3.49, median 3.4).
- Dining has 77 records without online ordering and 33 with it.
- Only 8 records (5.4%) offer table booking, while 140 (94.6%) do not.

## Conclusion

Dining is the largest category and has the highest total votes, while Buffet has the highest average cost for two. Table booking is uncommon, and online ordering is associated with higher ratings in this sample. These results describe only the 148 supplied records and should not be generalized to all Zomato restaurants.

## Author
   Amardeep Singh
   
