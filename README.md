# Instagram Liked Posts Analysis

## Overview

This project demonstrates an end-to-end data analysis workflow using an Instagram **Liked Posts** data export. Instead of using a preprocessed dataset, the project extracts information directly from Instagram's exported HTML files, transforms it into a structured dataset, performs data cleaning, categorizes posts based on hashtags, and generates visualizations.

The objective of this project is to showcase practical skills in web scraping, data preprocessing, exploratory data analysis (EDA), and data visualization using Python.

---

# Features

* Parse Instagram HTML export using BeautifulSoup
* Extract reel URLs, captions, hashtags, owner information, and timestamps
* Convert raw HTML into a structured Pandas DataFrame
* Clean and preprocess extracted data
* Categorize posts using hashtag-based keyword mapping
* Export cleaned data to CSV
* Generate visualizations using Matplotlib
* Modular workflow using separate Jupyter notebooks

---

# Project Structure

```text
Insta_Eda/
|
|___Cleaning/
|	|
|	|___insta_cleaning.ipynb
|	|___instagram_liked_post.csv
|	|___cleaned_instagram_liked_post.csv
|
|___Scraping/
|	|
|	|___insta_scraping.ipynb
|	|___liked_posts.html
|	|___liked_posts_tagged.html
|
|
|___Visualization/
|	|
|	|___insta_visualization.ipynb
|
|___assets/
|       |__all charts saved here
|
|___insta_report.ipynb
|
|___insta_report.html
|
|___requirement.txt
|
|___README.md
```

---

# Requirements

* Python 3.10+
* Jupyter Notebook

Install the required libraries:

```bash
pip install -r requirements.txt
```

or install manually:

```bash
pip install pandas numpy matplotlib beautifulsoup4 lxml
```

---

# Downloading Your Instagram Data

To use your own liked posts data:

1. Open Instagram.
2. Go to **Settings → Accounts Center**.
3. Navigate to:

```
Your information and permissions
        ↓
Download your information
```

4. Select:

* Some of your information
* Likes
* HTML format

5. Request the download.
6. Instagram will email you a ZIP file.
7. Extract the ZIP file.
8. Locate the **liked_posts.html** file.

Place the HTML file inside the project's **data/** folder.

---

# Running the Project

## Step 1 — Scrape the HTML

Open:

```
Scraping/insta_scraping.ipynb
```

Update the HTML file path if necessary.

Run every cell.

Output:

```
instagram_liked_post.csv
```

---

## Step 2 — Clean the Dataset

Open:

```
Cleaning/insta_cleaning.ipynb
```

Run all cells.

This notebook:

* removes unnecessary whitespace
* handles missing values
* formats the dataset
* prepares the data for analysis

Output:

```
cleaned_instagram_liked_post.csv
```

---

## Step 3 — Visualize the Data

Open:

```
Visualization/insta_visualization.ipynb
```

Run all cells.

The notebook generates visualizations such as:

* Category Distribution
* Top Liked Creators
* Most Frequent Hashtags
* Additional exploratory charts

---

# Workflow

```
Instagram HTML Export
        │
        ▼
BeautifulSoup Extraction
        │
        ▼
Pandas DataFrame
        │
        ▼
Data Cleaning
        │
        ▼
Category Classification
        │
        ▼
Visualization
```

---

# Category Classification

Posts are categorized using a keyword-based mapping built from hashtags.

Example categories include:

* Technology
* Sports
* Fitness
* Comedy
* Movies & TV
* Food
* Travel
* Education
* Other

---

# Technologies Used

* Python
* BeautifulSoup
* Pandas
* NumPy
* Matplotlib
* Jupyter Notebook

---

# Dataset

The original Instagram export contained approximately **1,500 liked posts**.

To protect privacy, this repository contains:

* A sanitized HTML sample
* An anonymized CSV dataset

Sensitive information such as reel URLs, usernames, owner names, and timestamps has been modified while preserving the original HTML structure used for data extraction.

---

# Skills Demonstrated

* HTML Parsing
* Web Scraping
* Data Extraction
* Data Cleaning
* Feature Engineering
* Exploratory Data Analysis (EDA)
* Data Visualization
* Working with Semi-Structured Data
* Python Programming

---

# Future Improvements

* NLP-based category classification
* Sentiment analysis of captions
* Interactive dashboard using Streamlit or Power BI
* Machine learning-based content classification
* Fully automated data processing pipeline

---

# Disclaimer

This repository is intended for educational and portfolio purposes.

The sample dataset included in this repository has been anonymized. Personal information, reel URLs, usernames, owner names, and timestamps have been modified to protect privacy while preserving the structure required for data extraction and analysis.
