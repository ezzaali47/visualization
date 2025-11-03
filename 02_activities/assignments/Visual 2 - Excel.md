# Data Visualization

## Assignment 3: Final Project

### Data Source: https://open.toronto.ca/dataset/police-annual-statistical-report-traffic-collisions/

### Visual 2 - Excel
> What software did you use to create your data visualization?
I used Microsoft Excel to create this dashboard.

> Who is your intended audience? 
The primary audience includes Toronto traffic safety analysts, city planners, and public safety departments. Secondary audiences include local residents interested in traffic risk patterns.
    
> What information or message are you trying to convey with your visualization? 
This dashboard aims to highlight injury collision patterns in Toronto over time and by day of the week. It also communicates which road users are involved most frequently (automobile, pedestrian, cyclist, motorcycle, passenger). The slicer enables users to explore collision trends by month, supporting flexible analysis and insight into seasonal patterns.
    
> What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
Simplicity: Limited visuals to one bar chart, one KPI panel, and a slicer to avoid clutter.
Consistent colors: Blue for bars and light neutral tones for backgrounds to maintain readability and visual hierarchy.
Legibility: Axis titles, data labels, and bold headers were applied to ensure clarity.
Layout structure: A clean grid layout was used, with the title and slicer on the left, main chart in the center, and collision type KPIs on the right.
    
> How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
The dashboard is fully reproducible because it uses pivot tables connected to the raw dataset, along with formulas and slicers. Users can refresh the pivot tables with new data, and the charts and KPI text automatically update. Although Excel is not a scripting environment, the process can be repeated by reopening the file and refreshing the source dataset, ensuring consistent results.
    
> How did you ensure that your data visualization is accessible?  
-High-contrast text and chart labels were used.
-Data labels provide exact numeric values so users do not rely solely on visual interpretation.
-A clean sans-serif font improves readability.
-Slicer buttons are large and clearly labeled to support ease of use and keyboard navigation.
    
> Who are the individuals and communities who might be impacted by your visualization?  
Communities impacted include Toronto residents, commuters, pedestrians, cyclists, and transportation planners. This visualization can inform safety programs, infrastructure decisions, and policy focused on reducing injuries and improving road safety.
    
> How did you choose which features of your chosen dataset to include or exclude from your visualization? 
I selected injury collisions, day-of-week patterns, and collision type categories because they provide clear insights into when injuries occur and who is involved. Location-level breakdowns and raw coordinate data were excluded to avoid overwhelming the dashboard and because the focus was on temporal and demographic trends rather than spatial mapping.
    
> What ‘underwater labour’ contributed to your final data visualization product?
Underlying work included cleaning data, converting categorical YES/NO fields into numeric flags for aggregation, building pivot tables, testing slicer connections, formatting KPI text boxes, and refining layout design. This foundational effort supports the polished and interactive final dashboard.