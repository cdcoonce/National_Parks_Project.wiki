This page showcases the visualizations created during the analysis of U.S. National Parks visitation data. Each plot is designed to highlight specific trends, patterns, and insights about park visits from 1904 to 2016.

---

### 1. Total Visitation Trends (1904–2016)

#### Description:

This line plot illustrates the overall visitation trends across all U.S. National Parks. The y-axis represents the total number of visitors, while the x-axis shows the years.

#### Purpose:

To identify whether visitation has increased or decreased over time and pinpoint any major changes or anomalies in visitation trends.

#### Visualization:

![Total National Park Visitation Plot](https://github.com/user-attachments/assets/1b16a1c2-eedd-41c1-81eb-c3d7e9d33931)

#### Insights:

- A steady increase in visitation over the years.
- Noticeable dips during significant historical events, such as the Great Depression or World War II.
- Peaks in visitation may align with economic booms or specific park promotions.

---

### 2. Regional Visitation Trends

#### Description:

A faceted line plot that displays visitation trends for the Pacific West (PW), Intermountain (IM), and Midwest (MW) regions.

#### Purpose:

To compare and contrast visitation trends across different regions and understand their contribution to national trends.

#### Visualization:

![Regional National Park Visitation Plot](https://github.com/user-attachments/assets/34753641-a7a6-4b76-bf8e-6e8faa1b59e9)

#### Insights:

- The Pacific West region shows the highest overall visitation.
- The Intermountain region has seen significant growth in recent decades.
- The Midwest region has relatively stable but lower visitation numbers compared to the other regions.

---

### 3. Heatmap of Total Visitation by State

#### Description:

A heatmap visualizing the total visitation for selected states in the western U.S. States with higher visitation numbers are shaded in red, while those with lower visitation are shaded in white.

#### Purpose:

To geographically represent state-level visitation and identify hotspots for national park visits.

#### Visualization:

![Heat map Western States](https://github.com/user-attachments/assets/cfb5592c-bde4-4ae3-b553-00519ff72bf5)

#### Insights:

- California, Wyoming, and Washington dominate in visitation numbers, likely due to iconic parks like Yosemite, Yellowstone, and Olympic.
- Neighboring states show moderate visitation, emphasizing the draw of specific landmark parks.

---

### 4. Bubble Plot of Top Parks by Total Visitors

#### Description:

A bubble plot mapping the most visited parks, where the size of the bubble represents total visitors. The map overlays the U.S. states and highlights the geographic distribution of the most popular parks.

#### Purpose:

To pinpoint which individual parks are the biggest attractions and where they are located.

#### Visualization:

![Bubble Plot Western States](https://github.com/user-attachments/assets/3afe3bf1-651c-4081-8c50-f0fa1f65e2fc)

#### Insights:

- Yellowstone, Yosemite, and Grand Canyon are among the top parks by visitation.
- Parks in the Pacific West and Intermountain regions dominate the list.

---

### 5. Routes from Helena, MT to National Parks

#### Description:

A map that follows the shortest routes from Helena, MT, to each national park in the western United States.

#### Purpose:

To gain insights into the routes and distance from my hometown to each national park.  

#### Visualization:

![Route To Parks By Distance](https://github.com/user-attachments/assets/72bcc6dc-e5dd-46ea-a88e-e88a982f9ad9)


#### Insights:

- There are 4 - 5 main roads that lead to groupings of parks.
- Based on the prevalence of "branching" in the farther-distanced parks, I may need to visit parks in groups to reduce the total miles driven.

---

### 6. Clustered Parks

#### Description:

A map showing parks grouped into clusters based on geographic proximity. Each cluster is assigned a unique color to visualize its boundaries.

#### Purpose:

To group parks for easier trip planning and sub-regional analysis.

#### Visualization:

![Clustered Parks By Distance](https://github.com/user-attachments/assets/41299a91-3ede-4910-b072-8abed0cfd52d)

#### Insights:

- Clustering simplifies trip planning by grouping nearby parks.
- Clusters align well with regional boundaries and geographic features.

---

### 6. Optimized Routes (TSP)

#### Description:

Maps showing the shortest routes to visit parks within each cluster, calculated using the Traveling Salesman Problem (TSP). Lines between parks represent optimized paths for efficient travel.

#### Purpose:

To provide practical itineraries for visiting multiple parks in a single trip.

#### Visualization:

![TSP Route Optimization Plot](https://github.com/user-attachments/assets/d60c9965-699a-4cec-bb0b-88865fc8fdc2)

#### Insights:

- Routes minimize travel time between parks within each cluster.
- Clustering helps focus trips on manageable regions without excessive travel.

---

### 7. Subclustered Parks with Refined Routes

#### Description:

Subclusters were created to refine routes further for larger clusters. This visualization displays the refined clusters and their associated optimized routes.

#### Purpose:

To ensure travel efficiency for areas with a high concentration of parks.

#### Visualization:

![TSP Clustered Route Optimization Plot](https://github.com/user-attachments/assets/a17183fa-815b-4544-a893-69a9b28498e3)

#### Insights:

- Subclusters create even more precise itineraries for high-density areas.
- Route refinement saves significant travel time in regions like California and the Rockies.