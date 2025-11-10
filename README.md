# 🏠 NewYork Airbnb EDA Project

> An exploratory data analysis on Airbnb listings to uncover insights about pricing, locations, and property trends.

---

## 📌 Table of Contents

- [About the Project](#about-the-project)
- [EDA Objectives](#eda-objectives)
- [Tools & Libraries Used](#tools--libraries-used)
- [Steps Performed](#steps-performed)
- [Key Findings & Insights](#key-findings--insights)

---

## 🧠 About the Project

This project performs exploratory data analysis on an Airbnb dataset to gain insights into property types, pricing patterns, host behavior, and geographic trends. The goal is to derive actionable insights for both hosts and customers using data-driven visualizations.

---

## 🎯 EDA Objectives

- Clean and preprocess the dataset
- Analyze room types and their price trends
- Visualize listings geographically
- Explore host activity and reviews
- Derive pricing insights for better business decisions

---

## 🛠 Tools & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

---

## 🔍 Steps Performed

1. **Importing the required Libraries**  
   - Imported the numpy,pandas,seaborn,matplotlib libraries.

2. **Loading the Dataset**  
   - Loaded the New York Airbnb dataset.

3. **Initial Exploration**  
   - Viewed shape,basic information, statistical summary.

4. **Data Cleaning**  
   - Handled Missing Values and Duplicates.

5. **Univariate Analysis**  
   - Ditribution price and availability_365.  

6. **Bivariate Analysis**  
   - Price v/s Neighbourhood.
   - Reviews v/s Neighbourhood.
   - Pairplot for Numerical Columns.
   - Geographical Distribution of Airbnb Listings.
   - Heatmap for Numerical Columns.

---

## 📌 Key Findings & Insights

- Price Distrubution - Most of the price listings are below 500 dollars.
- Most expensive room types - Entire homes/apartments
- Most Affordable room types - Private room and Shared room.
- Manhattan listings has the highest prices.    

---

## 🚀 How to Run

```bash
# Clone this repository
git clone https://github.com/vivek-3369/New_York_Airbnb_EDA_Project

# Navigate to the folder
cd New_York_Airbnb_EDA_Project

# Open the notebook
jupyter notebook new_york_airbnb_eda.ipynb

