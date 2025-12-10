# Airbnb Listings EDA Project: Barcelona 2023

---

## Project Overview
This project performs **Exploratory Data Analysis (EDA)** on Barcelona Airbnb data to uncover trends and patterns in rental listings. We use libraries like **Pandas, Numpy, Matplotlib, Seaborn, Folium** for cleaning, visualization, and analysis. 

---

## Objective
The goal of this project is to:
1. Analyze **room types, prices and availability** across different neighborhoods.
2. Understand **host behaviour** and listing patterns.
3. Detect potential **outliers** in prices.
4. Provide recommendations for guests and hosts based on insights.

---

## Dataset
The dataset contains **18321 entries and 18 features**, including:
- **id**: Unique identifier for each listing  
- **name**: Title of the Airbnb listing
- **host_id**: Unique identifier for each host 
- **host_name**: Name of the host  
- **neighbouhood_group**: Group (District) where the listing is located
- **neighbourhood**: Quarter where the listing is located
- **latitude/longitude**: Geolocation of listings  
- **price**: Nightly rental price  
- **room_type**: Type of accommodation (e.g., entire home, private room)
- **minimum_nights**: The minimum booking nights
- **number_of_reviews**: The total number of review of the listing
- **last_review**: The date of the last review
- **reviews_per_month**: Average monthly reviews for the listing
- **calculated_host_listings_count**: The number of listings the host published
- **availability_365**: Number of available days in the year
- **number_of_reviews_ltm**: The number of reviews in the last twelve months
- **license**: License reference of the property

---

## Steps and Workflow

### 1. Data Cleaning and Preparation
- **Handle missing data**: `host_name`,`price`, `last_review`, `reviews_per_month`, `license` columns had null values.
- **Fix data types**: Converted `id` and `host_id` to object; convert `last_review` to a **datetime** object.
- **Remove outliers**: Listings with price of the top 1% were capped to avoid skewed visualizations.
- **Split column**: Try to split `name` column as contains score and room layout details, but too complex, will keep trying.

### 2. EDA (Exploratory Data Analysis)
1. **Listing popularity and supply**:
   
   **Neighbourhood group and neighbourhood distribution**
   - Identified the most listed neighbourhood group and visualized the count of each neibourhood group using **bar plot**.
   - Identified the top 10 listed neighbourhood and visualized the count of these neighbourhood identified by different color as per the neighbourhood group each belongs to using **bar plot**.

   **Room type distribution**: 
   - Identified **Entire home/apt** as the most common room type.
   - Visualized the count of each room type using **bar plots**.

2. **Price analysis**
   - Used **histograms** to show the distribution of prices.
   - Used **violin plot** to show the distribution of prices as per room type.
   - Used **bar plot** to show and analyze the price variation by neighbourhood group.

3. **Review analysis**
   - Used scatterplot to check if the listings are old but still active or they have become dormant by comparing total number of reviews and number of reviews during last 12 months.
  
### 3. Geospatial and Advanced Visualization
- **Scatterplot**: To show the density of listings per location.
- **Folium Heatmap**: To show the density of listings per location on the map. ![density_of_listing](density_of_listings.png)
- **Folium Heatmap**: To see the price distribution per location on the map.![price_distribution](price_distribution.png)
- **Scatterplot**: To show the correlation between number of reviews and price as per neighbourhood group.
- **Pairplot**: To see correlations among `price`, `availability_365`, `is_licensed` and `minimum_nights`.
- **Heatmap**: Showing correlations among numerical features.

---

## Key Findings and Insights
1. **Price Trends**:  
   - **Eixample** has the highest number of listings and the highest price.
   - **Entire homes/apartments** cost significantly more than private or shared rooms.
   - The price of listings with higher **Number of reviews** tend to be lower.
   - **Licensed** is necessary condition to command the highest prices.

2. **Room Type Distribution**:  
   - **Entire homes/apartments** are the most common, but **private room** or **shared room** offer budget-friendly options.
