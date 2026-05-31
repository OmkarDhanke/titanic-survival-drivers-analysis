# Survival Outcome Analysis Using Power BI

![Power BI](https://img.shields.io/badge/PowerBI-Dashboard-F2C811?logo=powerbi) ![Data Analysis](https://img.shields.io/badge/Data-Analysis-blue) ![EDA](https://img.shields.io/badge/EDA-Exploratory%20Analysis-success)

---

# Project Overview

The Titanic dataset is one of the most widely used datasets for exploratory data analysis and data visualization. It contains demographic, socioeconomic, and travel-related information for passengers aboard the RMS Titanic, along with their survival status.

This project uses Power BI to explore survival patterns among passengers and identify which characteristics were most strongly associated with survival outcomes.

Through a series of interactive dashboards, the analysis examines how factors such as gender, age, passenger class, fare amount, and family size influenced the likelihood of survival.

---

# Executive Summary

The sinking of the RMS Titanic resulted in the loss of more than 1,500 lives and remains one of history's most studied maritime disasters.

Using passenger-level data, this project investigates survival outcomes across different demographic and travel-related groups. The analysis focuses on identifying trends, comparing passenger segments, and understanding which factors were most closely associated with survival.

The findings show clear differences across passenger groups. Gender, age, passenger class, and fare amount all demonstrated strong relationships with survival rates. By combining these variables through interactive visualizations, the dashboard provides a deeper understanding of the patterns hidden within the dataset.

---

## Project Objective

The objective of this project was to use Power BI to explore passenger-level survival patterns and identify how demographic, socioeconomic, and travel-related factors influenced survival outcomes during the Titanic disaster.

The project focuses on dashboard design, exploratory data analysis, DAX calculations, and interactive reporting.

---

# Dataset Overview

The dataset contains passenger information including:

* Survival Status
* Passenger Class
* Gender
* Age
* Fare Paid
* Family Relationships
* Embarkation Port

Each record represents an individual passenger aboard the Titanic.

---

## Analysis Questions

The project was built around the following questions:

* Which passenger groups experienced the highest survival rates?
* How did survival differ between men and women?
* Did age influence survival outcomes?
* How did passenger class affect survival?
* Was there a relationship between fare amount and survival?
* Did family size influence the likelihood of survival?

---

## Dashboard Overview

The dashboard is divided into three sections, each focusing on a different aspect of survival analysis.

---

## Dashboard Walkthrough

## Page 1 Crisis Decisions

![Crisis Decisions Dashboard](Dashboard/Crisis_Decisions.png)

### Purpose

Explore survival outcomes across demographic groups.

### What This Page Shows

* Total Passengers
* Total Survivors
* Overall Survival Rate
* Survival Rate by Gender
* Survival Rate by Age Group
* Passenger Distribution by Age Group

### Key Findings

The dashboard reveals substantial differences in survival rates across demographic categories.

Female passengers experienced significantly higher survival rates than male passengers, while younger passengers generally showed better outcomes than older age groups.

The age distribution chart also provides context by showing how passengers were distributed across demographic segments.

### What This Analysis Reveals

Gender and age were among the strongest factors associated with survival outcomes.

---

## Page 2 Access & Privilege

![Access & Privilege Dashboard](Dashboard/Access_&_Privilege.png)

### Purpose

Investigate how passenger class and ticket fare relate to survival outcomes.

### What This Page Shows

* Survival Rate by Passenger Class
* Survival Rate by Fare Range
* Fare vs Survival Scatter Analysis
* Passenger Class Filters
* Embarkation Filters

### Key Findings

Passengers traveling in first class experienced notably higher survival rates than those traveling in lower classes.

Similarly, passengers who paid higher fares generally demonstrated stronger survival outcomes.

The scatter analysis highlights the relationship between ticket fare and survival probability across individual passengers.

### What This Analysis Reveals

Socioeconomic and travel-related factors appear to have had a meaningful influence on survival outcomes.

---

## Page 3 Decision vs Access

![Decision vs Access Dashboard](Dashboard/Decision_vs_Access.png)

### Purpose

Examine how multiple passenger characteristics interact with survival outcomes.

### What This Page Shows

* Survival Rate by Gender and Passenger Class
* Survival Rate by Family Size Group
* Passenger-Level Details
* Interactive Filters

### Key Findings

Survival patterns become more nuanced when multiple variables are analyzed together.

Female passengers consistently achieved higher survival rates across passenger classes, while first-class passengers generally outperformed passengers in lower classes.

Family size also appears to influence survival outcomes, suggesting that passenger relationships may have played a role during evacuation.

### What This Analysis Reveals

Survival outcomes were influenced by a combination of demographic, socioeconomic, and family-related factors rather than any single characteristic.

---

## Methodology & Technical Design

## Data Preparation

Data preparation was completed using Power Query.

Key steps included:

* Handling missing values
* Standardizing categorical fields
* Validating records
* Creating derived analytical features

---

## Feature Engineering

Additional fields were created to support analysis:

* Age Groups
* Fare Ranges
* Family Size
* Family Size Categories
* Passenger Class Labels

---

## Data Modeling

DAX measures were developed to calculate:

* Survival Counts
* Survival Rates
* Passenger Totals
* Segment-Level Comparisons

The model was optimized for interactive filtering and dashboard exploration.

---

## Dashboard Development

The dashboard was developed using:

* KPI Cards
* Bar Charts
* Scatter Plots
* Matrix Tables
* Interactive Slicers
* Drill-Through Functionality

---

# Key Findings

### Gender Had the Strongest Relationship With Survival

Female passengers demonstrated survival rates more than twice those of male passengers.

### Children Demonstrated Higher Survival Rates

Younger passengers generally achieved better outcomes than adult age groups.

### Passenger Class Was Highly Influential

First-class passengers experienced considerably higher survival rates than passengers traveling in lower classes.

### Fare Amount Was Associated With Survival

Passengers paying higher fares generally showed stronger survival outcomes.

### Survival Was Influenced by Multiple Factors

Combining demographic and travel-related variables revealed more detailed survival patterns than analyzing a single variable alone.

---

# Technology Stack

* Power BI
* Power Query
* DAX
* CSV Data Source
* Data Modeling
* Interactive Dashboard Design
