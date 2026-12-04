# Zomato Exploratory Data Analysis (EDA)

## Project Overview

This project explores a Zomato restaurant dataset using Python. It
examines restaurant categories, customer votes, ratings, online-ordering
availability, table booking, and the approximate cost for two people.
Pandas is used to prepare and summarize the data, while Matplotlib and
Seaborn are used for visualization.

## Objectives

-   Inspect the dataset structure and summary statistics.
-   Prepare rating values and column names for analysis.
-   Check for missing values and duplicate records.
-   Compare restaurant types by votes, record count, average rating, and
    approximate cost.
-   Explore the relationship between ratings, votes, and online-ordering
    availability.

## Tools and Libraries

-   Python
-   Jupyter Notebook
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn

## Dataset

The supplied CSV file, `zomato_data(1).csv`, contains **148 restaurant
records and 7 columns**.

  Column                          Description
  ------------------------------- -----------------------------------
  `Restaurant Name`               Restaurant name
  `Online_Order`                  Online-order availability
  `Book_Table`                    Table-booking availability
  `Rate`                          Restaurant rating in `x/5` format
  `Votes`                         Number of customer votes
  `Approx_Cost(For Two People)`   Approximate cost for two people
  `Listed_In(Type)`               Restaurant category

The analysis is performed at the restaurant-record level.

## Data Cleaning

-   Converted ratings from text values such as `4.1/5` to numeric
    values.
-   Standardized column names to lowercase.
-   Renamed the approximate-cost column to `approx_cost`.
-   Checked the dataset for missing values and duplicate rows.

**Result:** No missing values and no fully duplicated rows were found.

## Exploratory Data Analysis

The project investigates the following questions:

1.  How many customer votes has each restaurant type received?
2.  How many restaurants offer table booking?
3.  Which five restaurants have the highest number of votes?
4.  Is there a relationship between restaurant ratings and customer
    votes?
5.  What is the average rating for each restaurant type?
6.  Which restaurant type is most common in the dataset?
7.  What ratings do restaurants most commonly receive?
8.  Which restaurant type has the highest average cost for two people?
9.  Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

The analysis uses grouped summaries and visualizations, including bar
plots, a pie chart, a scatter plot, a histogram, a box plot, and a
heatmap.

## Key Findings

-   **Dining** is the most common category, accounting for 110 of 148
    records (74.3%).
-   Dining has the highest total customer votes, with **20,363**.
-   Table booking is available in 8 records (5.4%); 140 records (94.6%)
    do not offer it.
-   **Empire Restaurant** has the highest vote count (4,884), followed
    by **Meghana Foods** (4,401).
-   Ratings and votes have a moderate positive correlation (**r ≈
    0.49**); this does not establish causation.
-   The **other** category has the highest average rating (**3.91/5**).
-   The most frequent rating is **3.8**; the overall mean rating is
    **3.63**.
-   **Buffet** has the highest average approximate cost for two
    (**671.43**).
-   Restaurants with online ordering have a higher average rating
    (**3.86**) than those without online ordering (**3.49**).
-   Dining has the largest number of records without online ordering,
    with **77**.

## Conclusion

In this sample, Dining is the largest category and receives the highest
total number of votes, while Buffet has the highest average approximate
cost for two. The other category has the highest mean rating, though it
contains relatively few records. Table booking is uncommon, and
online-ordering availability is associated with higher ratings in the
dataset.

These findings describe only the **148 supplied records** and should not
be generalized to all Zomato restaurants.
