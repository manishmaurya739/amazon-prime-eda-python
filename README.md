# Amazon Prime Titles — Exploratory Data Analysis (EDA)
This project performs an Exploratory Data Analysis (EDA) on the Amazon Prime Video dataset (`amazon_prime_titles.csv`, containing **9,668 titles**) using Python to uncover trends in content types, genres, release years, countries, directors, and durations.

## Tools & Libraries Used
* **Python**
* **Pandas & NumPy** (Data cleaning and manipulation)
* **Matplotlib & Seaborn** (Data visualization)
* **Google Colab** (Development environment)

## Data Cleaning Performed
* Dropped unnecessary columns (`show_id`, `description`).
* Checked for duplicates (**0 duplicate rows found**).
* Handled missing values:
  * Filled missing `director`, `cast`, and `country` with `"Unavailable"`.
  * Forward-filled `date_added` and converted it to `datetime` format.
  * Filled missing `rating` values using the column's mode.

## Key Insights & Analysis
* **Content Type:** Compared the distribution and ratio of **Movies vs TV Shows** on the platform.
* **Top Countries:** The **United States**, **India**, and the **United Kingdom** lead in total content available (excluding unavailable entries).
* **Top Directors:** Analyzed the most prolific directors, led by **Mark Knight (113 titles)**, **Cannis Holder (61)**, and **Moonbug Entertainment (37)**.
* **Release Trends:** Visualized content volume across the **top 10 release years**, broken down by Movies and TV Shows.
* **Genre Distribution:** Split and exploded multi-genre entries (`listed_in`) to analyze the most common genres.
* **Duration Analysis:** Examined the longest movies (in minutes) and TV shows with the most seasons.

## Files in this Repository
* `amazon_prime.ipynb` — Complete Jupyter/Colab notebook with code, visualizations, and outputs.
