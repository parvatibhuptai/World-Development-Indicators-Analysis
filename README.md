# Exploring Economic and Institutional Patterns Across Countries

An exploratory data analysis (EDA) project demonstrating how open data can uncover global trends in economic classifications, regional diversity, and national accounting standards. 

## Project Overview
This project explores the World Development Indicators Country dataset to analyze the relationship between a country's economic status and the modernization of its statistical and institutional infrastructure. The primary goal is to examine global methodologies, highlight data gaps, and uncover how economic wealth influences data collection practices.

## Dataset
*   **File:** `WDICountry.csv`
*   **Source:** The World Bank DataBank
*   **Description:** Standardized metadata for global economies spanning 1960–2024, focusing on key features like `Income Group`, `System of National Accounts`, and `Latest population census`.

## Tech Stack
*   **Environment:** Jupyter Notebook
*   **Language:** Python 3
*   **Libraries:** 
    *   `pandas`: For data wrangling, cleaning, and handling missing values.
    *   `numpy`: For numerical operations and data type conversions.
    *   `matplotlib.pyplot` & `seaborn`: For generating clear, statistical data visualizations.

## Key Analysis & Visualizations
The analysis involved loading the data, parsing missing `NaN` values, converting categorical census years to numeric formats, and generating the following core visualizations:
1.  **National Accounting Systems by Income:** A horizontal count plot comparing the adoption of older vs. newer accounting systems across different income brackets.
2.  **Population Census Year Distribution:** A boxplot analyzing the spread, median, and outliers of the most recent population census years categorized by income groups.
3.  **Recent Census Frequency & Modernization:** A stacked bar chart highlighting the correlation between income groups conducting a recent census (>= 2015) and simultaneously adopting the newest '2008 System of National Accounts'.

## Key Business & Policy Insights
*   **Economic Status Drives Modernization:** High-income countries are significantly more likely to adopt the newest international accounting standards (SNA 2008) and conduct recent population censuses.
*   **The Global Data Divide:** There is a noticeable lag in institutional modernization among low-income countries, many of which rely on older accounting methodologies (e.g., SNA 1993 or 1968) and possess outdated census records.
*   **Infrastructure Implications:** The missing values and data gaps identified in this analysis underscore the need for international organizations to target investments toward statistical capacity-building in developing nations.
