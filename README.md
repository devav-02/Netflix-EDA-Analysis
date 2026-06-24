# 🎬 Netflix EDA Analysis

A comprehensive Exploratory Data Analysis (EDA) and Data Visualization project on the Netflix Dataset using Python, Pandas, and Matplotlib.

This project focuses on transforming raw Netflix content data into meaningful insights through data cleaning, exploration, and visualization techniques.

---

## 📌 Project Overview

Netflix hosts thousands of Movies and TV Shows across different countries, genres, ratings, and release years.

The goal of this project is to analyze Netflix's content library and answer important business questions using data visualization and exploratory data analysis techniques.

Through this project, I explored:

- Movies vs TV Shows distribution
- Content rating analysis
- Release trends over the years
- Movie duration distribution
- Relationship between release year and content count
- Top content-producing countries
- Data cleaning and preprocessing

---

## 🛠️ Technologies Used
![Python](https://img.shields.io/badge/Python-3.10-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![EDA](https://img.shields.io/badge/EDA-Project-red)

---

## 📂 Project Structure

```text
Netflix-EDA-Analysis/

├── data/
│   └── netflix_titles.csv

├── notebooks/
│   └── netflix_analysis.ipynb

├── images/
│   ├── Movies_vs_TVShows.png
│   ├── Ratings_Distribution.png
│   ├── Release_Trend.png
│   ├── Duration_Histogram.png
│   └── Top_Countries.png

├── README.md
├── requirements.txt
└── .gitignore
```

---

# 🔄 Project Workflow

## 1️⃣ Data Loading

The dataset was loaded using Pandas.

```python
import pandas as pd

data = pd.read_csv("netflix_titles.csv")
```

---

## 2️⃣ Data Cleaning

Performed several preprocessing steps:

- Removed missing values
- Checked data types
- Handled inconsistent records
- Removed unnecessary entries
- Prepared data for visualization

Functions used:

```python
dropna()
isnull()
info()
describe()
```

---

## 3️⃣ Data Exploration

To understand the dataset:

```python
data.head()
data.info()
data.describe()
```

This helped identify:

- Number of rows and columns
- Missing values
- Data types
- Statistical summaries

---

# 📊 Data Visualizations

## 1. Movies vs TV Shows

### Question

How many Movies and TV Shows are available on Netflix?

### Visualization

Bar Chart

### Matplotlib Function

```python
plt.bar()
```

### Insight

Movies dominate the Netflix catalog and represent the majority of available content.

### Business Meaning

Netflix focuses more heavily on movie acquisition and production than TV Shows.

---

## 2. Content Ratings Distribution

### Question

What is the percentage distribution of content ratings?

### Visualization

Pie Chart

### Matplotlib Function

```python
plt.pie()
```

### Insight

TV-MA and mature audience content account for a significant portion of Netflix's catalog.

### Business Meaning

Netflix primarily targets mature audiences through its content offerings.

---

## 3. Content Release Trend

### Question

How has Netflix content changed over time?

### Visualization

Line Plot

### Matplotlib Function

```python
plt.plot()
```

### Insight

Content releases increased significantly over recent years.

### Business Meaning

Netflix has continuously expanded its content library to support global growth.

---

## 4. Movie Duration Distribution

### Question

What is the distribution of movie durations?

### Visualization

Histogram

### Matplotlib Function

```python
plt.hist()
```

### Insight

Most Netflix movies fall within a standard feature-length duration range.

### Business Meaning

Viewers generally prefer medium-length content, which aligns with Netflix's content strategy.

---

## 5. Release Year vs Content Count

### Question

Is there any relationship between release year and content count?

### Visualization

Scatter Plot

### Matplotlib Function

```python
plt.scatter()
```

### Insight

Recent years contain a higher concentration of Netflix content.

### Business Meaning

Netflix has accelerated content production and acquisition in recent years.

---

## 6. Top Countries Producing Netflix Content

### Question

Which countries contribute the most content?

### Visualization

Horizontal Bar Chart

### Matplotlib Function

```python
plt.barh()
```

### Insight

A small number of countries contribute a large percentage of Netflix content.

### Business Meaning

Netflix's content ecosystem is heavily influenced by major entertainment markets.

---

## 7. Comparative Analysis using Subplots

### Visualization

Subplots

### Matplotlib Functions

```python
plt.subplot()
plt.subplots()
```

### Purpose

Used multiple visualizations together for easier comparison and storytelling.

Concepts Applied:

- Figure Layout
- Axes Management
- Tight Layout
- Multiple Chart Types

---

# 📚 Concepts Learned

Through this project, I gained hands-on experience with:

## Pandas

- read_csv()
- head()
- tail()
- info()
- describe()
- dropna()
- value_counts()
- filtering
- grouping

## Matplotlib

- Line Charts
- Bar Charts
- Pie Charts
- Histograms
- Scatter Plots
- Subplots
- Figure Customization
- Grid System
- Labels and Titles
- Saving Figures

## Data Analysis

- Data Cleaning
- Missing Value Handling
- Exploratory Data Analysis (EDA)
- Trend Analysis
- Distribution Analysis
- Data Visualization
- Business Insights

---

# 🎯 Key Findings

- Movies significantly outnumber TV Shows.
- Mature-rated content dominates the platform.
- Content additions have increased rapidly over recent years.
- Most movies fall within a common duration range.
- Major entertainment-producing countries contribute the majority of Netflix content.

---

# 🚀 Future Improvements

- Interactive Dashboards using Plotly
- Data Storytelling Reports
- Genre-Based Analysis
- Recommendation System
- Machine Learning Models

---

# 📈 Outcome

This project demonstrates the complete workflow of a real-world Data Analysis project, from data cleaning and preprocessing to visualization and business insight generation.

It also showcases practical skills in:

- Python
- Pandas
- Matplotlib
- Exploratory Data Analysis
- Data Visualization
- GitHub Project Management

---

## 👨‍💻 Author

**Abhishek Vishwakarma**

Aspiring Generative AI Engineer | Python Developer | Data Analysis Enthusiast

---

⭐ If you found this project useful, consider giving it a star.
