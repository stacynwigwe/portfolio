---
layout: default
title: "Shopify App Store Analysis"
kind: "Academic project · Power BI"
permalink: /projects/shopify/
---

I built a Power BI report to explore app ratings, review activity and developer responses in the Shopify App Store.

## Dashboard views

### 1. KPI: Unique Apps Count
![Unique Apps Count]({{ '/shopify-powerbi/Screenshot-01.png' | relative_url }})
_a KPI visual displaying the total number of unique apps on the Shopify App Store._

### 2. Line Chart: Reviews Over Time
![Reviews Over Time]({{ '/shopify-powerbi/Screenshot-02.png' | relative_url }})
_a line chart showing the sum of reviews over time (based on the `lastmod` date), illustrating the review trends across apps._

### 3. Scatterplot: Review Count vs Average Rating
![Review Count vs Avg Rating]({{ '/shopify-powerbi/Screenshot-03.png' | relative_url }})
_a scatterplot analyzing the relationship between the number of reviews and the average app rating, highlighting how app popularity correlates with user feedback._

### 4. KPI: Helpful Reviews Score
![Helpful Reviews Score]({{ '/shopify-powerbi/Screenshot-04.png' | relative_url }})
_a KPI card with the calculated column `helpful_reviews`, which multiplies rating by 1+helpful_count to emphasize the importance of helpful feedback._

### 5. Scatterplot: Developer Responsiveness
![Developer Responsiveness]({{ '/shopify-powerbi/Screenshot-05.png' | relative_url }})
_a scatterplot comparing average app ratings with developer responsiveness (based on whether a developer replied to user reviews)._

### 6. Bar Chart: Developer Quality
![Developer Quality]({{ '/shopify-powerbi/Screenshot-08.png' | relative_url }})
_a bar chart illustrating the sum of app ratings for each developer, providing insight into overall performance._

### 7. Bar Chart: Responsiveness Compared
![Responsiveness Compared]({{ '/shopify-powerbi/Screenshot-07.png' | relative_url }})
_a bar chart that emphasizes the average helpful review score by developer, offering a more nuanced view of app quality._

### 8. Bar Chart: Developer Performance (Filtered)
![Developer Performance]({{ '/shopify-powerbi/Screenshot-06.png' | relative_url }})
_a bar chart analyzing developer responsiveness, filtered to show only apps with more than 500 reviews._


## Interpretation
The report explores relationships between review volume, ratings and developer responsiveness. These comparisons are descriptive; they do not establish that developer replies cause higher ratings. The developer rating totals also reflect the number of apps and reviews represented.

## Tools
Power BI, Power Query, DAX, Excel and GitHub.
