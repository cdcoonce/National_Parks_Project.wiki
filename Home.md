# Overview

## Welcome to the National Parks Visitation Project Wiki!

This project analyzes visitation trends in U.S. National Parks from 1904 to 2016, focusing on identifying the most popular parks and optimizing trip itineraries using clustering and the Traveling Salesman Problem (TSP).

Goals:

- Understand visitation trends across regions, states, and parks.
- Optimize travel routes for efficient park visits.
- Provide insights through visualizations and data modeling.

# Analysis Workflow

### 1. Data Cleaning and Preparation

- Address missing values.
- Convert columns to appropriate data types.
- Subset data for specific regions, states, and parks.

### 2. Exploratory Data Analysis

- Analyze visitation trends across time and regions.
- Identify states and parks with the highest visitation numbers.

### 3. Visualization

- Create line plots, heatmaps, and bubble plots to visualize trends and insights.

### 4. Clustering

- Perform hierarchical clustering to group parks by proximity.
- Subcluster parks within larger clusters for finer granularity.

### 5. Route Optimization

- Solve the TSP for clusters and subclusters to find the shortest routes for visiting parks.

# Data Sources

### Primary Dataset:

- Source: [data.world](https://data.world/inform8n/us-national-parks-visitation-1904-2016-with-boundaries/workspace/file?filename=All+National+Parks+Visitation+1904-2016.csv)
- Description: The dataset contains visitation records for U.S. National Parks from 1904 to 2016, including park names, regions, states, and annual visitor numbers.

### Additional Data:

- Geographic coordinates for parks were sourced and compiled manually to support clustering and route optimization.

# Getting Started

### Prerequisites:

- R: The primary programming language used.
- RStudio: Recommended IDE for running the project.
- R Packages: Install required libraries listed in the national_parks_visitation_analysis.Rmd file.

#### Steps to Clone and Run:

1. Clone the repository:

``` bash
git clone https://github.com/username/national-parks-project.git
```

2. Navigate to the project directory:

``` bash
cd national-parks-project
```

3. Open the national_parks_visitation_analysis.Rmd file in RStudio.
4. Run the script to reproduce the analysis.

# Visualizations

### Examples:

1. Total Visitation Trends (1904–2016):
2. Heatmap of State Visitation:
3. Clustered National Parks:
4. Optimized Routes for Park Visits:

# Clustering and Route Optimization

### Clustering:

- Hierarchical clustering was used to group parks based on latitude and longitude.
- Sub-clusters were created for better route planning.

### Traveling Salesman Problem (TSP):

- TSP was solved for each cluster using the TSP package in R.
- Routes were visualized on a map to highlight efficient park visits.

Code Highlights:

Key scripts for clustering and route optimization can be found in the [Clustering and TSP Section](https://github.com/cdcoonce/National_Parks_Project/wiki/Home/#analysis-workflow).

# Future Enhancements

### Ideas for Improvement:

1. Add additional datasets for park amenities and activities.
2. Use sentiment analysis to incorporate user reviews into decision-making.
3. Build an interactive dashboard for planning park visits based on trends and route optimization.

# Contact

### For any questions, suggestions, or contributions, please:
- Open an issue in the [GitHub Repository](https://github.com/cdcoonce/national_parks_project/issues).
- Reach out to the project owner at [charlescoonce@gmail.com](mailto:charlescoonce@gmail.com).
