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
