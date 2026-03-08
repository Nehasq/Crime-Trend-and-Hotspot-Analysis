# Crime Trend and Hotspot Analysis (Montgomery County)

## Project Overview

This project performs a **data-driven analysis of crimes against persons in Montgomery County, Maryland (2018–2022)** using exploratory data analysis and statistical techniques. The goal of the project is to uncover **crime trends, identify geographic hotspots, and understand relationships between crime types, locations, and temporal factors.** 

The analysis applies data preprocessing, statistical analysis, and visualisation techniques to extract meaningful insights from a large real-world crime dataset.

---

## Dataset

The dataset contains **over 300,000 crime records** collected according to the **National Incident-Based Reporting System (NIBRS)** and sourced from publicly available government data. 

Features include:

* Crime type
* Incident location
* Date and time
* Police district
* Victim count
* Geographic coordinates (latitude/longitude)

---

## Key Objectives

The analysis aims to answer several key questions:

* What are the **crime trends between 2018 and 2022**?
* Which **areas are crime hotspots**?
* How do **crime types vary across locations**?
* Is there a relationship between **crime occurrence and time of day**?
* How does **population density relate to crime patterns**?
* How efficient are different **police districts at resolving incidents**?

---

## Data Processing

Before analysis, several **data preprocessing and cleaning steps** were performed:

* Handling missing values using domain-based imputation
* Removing irrelevant or inconsistent records
* Correcting data formatting errors
* Deduplicating incident records
* Transforming and standardising categorical variables

These steps ensured the dataset was reliable for further analysis.

---

## Exploratory Data Analysis

Exploratory Data Analysis (EDA) was used to understand patterns within the dataset.

The analysis included:

* Descriptive statistics
* Frequency analysis of crime types
* Time-based crime trend analysis
* Geographic crime distribution
* Crime hotspot identification
* Correlation analysis between crime types and locations

Several visualisations were created to support these insights.

---

## Key Insights

Key findings from the analysis include:

* **Assault is the most common crime type** across Montgomery County.
* **Silver Spring consistently appears as the primary crime hotspot.**
* Crime rates **decreased during COVID-19 lockdowns** and increased again afterward.
* **Residential areas and streets** show the highest concentration of crimes.
* Higher **population density correlates with increased crime incidents.**
* Police districts vary significantly in **crime resolution efficiency.**

---

## Tools and Technologies

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Jupyter Notebook**

---

## Project Structure

```
crime-analysis/
│
├── data/
├── notebooks/
│   └── crime_analysis.ipynb
├── visualisations/
├── report/
│   └── project_report.pdf
└── README.md
```

---

## Future Improvements

Future work could include:

* Applying **machine learning models for crime prediction**
* Integrating **demographic and socioeconomic datasets**
* Developing **interactive dashboards for crime monitoring**
* Implementing **geospatial analysis using GIS tools**

