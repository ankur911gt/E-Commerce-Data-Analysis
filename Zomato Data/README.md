# Zomato Data Analysis

A comprehensive data analysis project exploring restaurant data from Zomato, including restaurant types, ratings, online ordering preferences, and customer engagement metrics.

## 📊 Overview

This project analyzes Zomato restaurant data to uncover insights about:
- Restaurant type distribution and popularity
- Rating patterns across different restaurant categories
- Online ordering availability trends
- Customer voting patterns
- Top and bottom-rated restaurants

## 📁 Files

- `zomato.ipynb` - Main Jupyter notebook containing all analysis code
- `Zomato-data.csv` - Dataset with restaurant information
- `README.md` - This file

## 🔧 Requirements

The project uses the following Python libraries:
- **pandas** - Data manipulation and analysis
- **numpy** - Numerical computing
- **matplotlib** - Basic plotting
- **seaborn** - Statistical data visualization

Install dependencies using:
```bash
pip install pandas numpy matplotlib seaborn
```

## 📋 Dataset Information

The dataset contains **148 restaurants** with the following columns:
- `name` - Restaurant name
- `online_order` - Whether online ordering is available (Yes/No)
- `book_table` - Whether table booking is available (Yes/No)
- `rate` - Restaurant rating (on a 5-point scale)
- `votes` - Number of customer votes/reviews
- `approx_cost(for two people)` - Approximate cost for two people
- `listed_in(type)` - Restaurant type/category

### Restaurant Types in Dataset
- **Buffet**
- **Cafes**
- **Dining**
- **other**

## 🧹 Data Cleaning

### Rate Conversion
The rating column initially contained values in the format "4.1/5". A custom function (`handleRate`) was created to:
1. Convert the rating string to extract the numeric value
2. Convert to float format for numerical analysis

**Result**: Ratings are now stored as decimal numbers (e.g., 4.1 instead of "4.1/5")

## 📈 Analysis Sections

### 1. Exploring Restaurant Types

#### 1.1 Most Popular Restaurant Types
- **Visualization**: Count plot showing the distribution of restaurants across different types
- **Purpose**: Identifies which restaurant categories are most common in the dataset

#### 1.2 Votes per Restaurant Type
- **Visualization**: Line plot showing total votes aggregated by restaurant type
- **Purpose**: Determines which restaurant types receive the most customer engagement
- **Finding**: Empire Restaurant has the maximum votes (4,884 votes)

### 2. Online Order Availability Analysis

#### 2.1 Overall Online Order Distribution
- **Visualization**: Count plot showing Yes/No distribution for online ordering

#### 2.2 Online Order by Restaurant Type
- **Visualization**: Grouped count plot showing online order availability (Yes/No) for each restaurant type
- **Color Coding**:
  - 🟢 **Green** = Yes (online order available)
  - 🔴 **Red** = No (online order not available)
- **Purpose**: Analyzes which restaurant types are more likely to offer online ordering

### 3. Rating Analysis

#### 3.1 Overall Rating Distribution
- **Visualization**: Histogram with KDE (Kernel Density Estimation) curve
- **Purpose**: Shows the overall distribution of restaurant ratings across the dataset

#### 3.2 Rating Distribution by Restaurant Type
- **Visualization**: Four separate count plots (one for each restaurant type)
- **Features**:
  - Each plot shows rating distribution for a specific restaurant type
  - Color-coded by online order availability (Green=Yes, Red=No)
  - Arranged in a 2x2 subplot grid
- **Purpose**: Compare rating patterns across different restaurant categories

#### 3.3 Average Ratings by Restaurant Type
- **Visualization**: Bar chart with value labels
- **Findings** (Average ratings):
  - **other**: 3.91
  - **Buffet**: 3.84
  - **Cafes**: 3.77
  - **Dining**: 3.57

#### 3.4 Top 10 Most Rated Restaurants
- **Visualization**: Horizontal bar chart
- **Details**: Shows restaurant name, rating, type, and vote count
- **Top Restaurant**: Onesta (4.6 rating) - appears in both Cafes and other categories

#### 3.5 Top 10 Least Rated Restaurants
- **Visualization**: Horizontal bar chart with color gradient (red-yellow-green)
- **Details**: Identifies restaurants with the lowest ratings
- **Lowest Rating**: Nandhini Deluxe (2.6 rating)

### 4. Advanced Analysis

#### 4.1 Ratings Comparison - Online vs Offline Orders
- **Visualization**: Box plot
- **Purpose**: Compare rating distributions between restaurants with and without online ordering
- **Insight**: Helps identify if online ordering capability affects restaurant ratings

#### 4.2 Order Mode Preferences by Restaurant Type
- **Visualization**: Heatmap
- **Purpose**: Shows the relationship between restaurant types and online order availability
- **Color Scheme**: YlGnBu (Yellow-Green-Blue) colormap with annotations showing counts

## 🎨 Color Scheme Standards

Throughout the analysis, a consistent color palette is used for online ordering:
- **Green** 🟢 = Yes (online order available)
- **Red** 🔴 = No (online order not available)

This color coding is applied consistently across all visualizations that involve online order availability.

## 📊 Key Insights

1. **Restaurant Type Popularity**: The dataset shows varying distributions across Buffet, Cafes, Dining, and other categories

2. **Customer Engagement**: Empire Restaurant leads with the highest number of votes (4,884), indicating strong customer engagement

3. **Rating Patterns**: 
   - "other" category has the highest average rating (3.91)
   - Dining restaurants have the lowest average rating (3.57)

4. **Online Ordering Trends**: The analysis reveals patterns in online ordering availability across different restaurant types, with clear visual distinction using green/red color coding

5. **Top Performers**: Onesta appears to be a standout performer with a 4.6 rating across multiple categories

## 🚀 How to Run

1. Open the `zomato.ipynb` notebook in Jupyter Notebook or JupyterLab
2. Ensure the `Zomato-data.csv` file is in the same directory
3. Run all cells sequentially (Cell → Run All)
4. Visualizations will be displayed inline as the code executes

## 📝 Notes

- The notebook uses `%pip install` for package installation (works in Jupyter environments)
- All plots are configured with appropriate sizing, labels, and legends for clarity
- The analysis follows a structured approach: data loading → cleaning → exploration → visualization → insights

## 🔍 Future Analysis Opportunities

- Correlation analysis between cost and ratings
- Geographic distribution (if location data is available)
- Seasonal trends in ratings/votes
- Table booking vs online ordering preference analysis
- Customer sentiment analysis based on votes and ratings

---

**Created for**: Data Analysis Project  
**Dataset**: Zomato Restaurant Data  
**Analysis Date**: 2024

