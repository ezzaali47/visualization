# Data Visualization

## Assignment 3: Final Project

### Data Source: https://open.toronto.ca/dataset/police-annual-statistical-report-traffic-collisions/

### Visual 1 - Python
> What software did you use to create your data visualization?
I created this data visualization using Python, specifically the pandas library for data processing and matplotlib for plotting.

> Who is your intended audience? 
The primary audience includes Toronto traffic safety analysts, city planners, and public safety departments. Secondary audiences include local residents interested in traffic risk patterns.
    
> What information or message are you trying to convey with your visualization? 
This chart communicates the distribution of injury collisions throughout the day, highlighting differences between weekdays and weekends. The stacked format allows the viewer to immediately see both the total number of collisions per hour and how weekdays and weekends contribute to the total. Peaks indicate the hours with the highest collision risk, often corresponding to morning and evening traffic periods.
    
> What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
Clarity: Used a stacked bar format to show totals and breakdowns simultaneously.
Color: Chose contrasting, colorblind-friendly colors (steelblue for weekdays, tomato for weekends) to differentiate the two segments.
Labels & Axes: Added clear titles, axis labels, and legends for accessibility and readability.
Layout: Set figure size and rotated x-axis labels minimally to ensure all hour labels are readable.
    
> How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
The visualization is fully reproducible because the Python script processes the raw CSV dataset directly. Anyone with the same CSV file and script can recreate the chart exactly, ensuring transparency and repeatability.
    
> How did you ensure that your data visualization is accessible?  
The design considers colorblind accessibility through clear contrasting colors. Axis labels, title, and legend are all descriptive, allowing viewers to interpret the chart without ambiguity. The bar heights provide visual cues even for those who cannot differentiate colors.
    
> Who are the individuals and communities who might be impacted by your visualization?  
- Traffic safety organizations can prioritize interventions during high-risk hours.
- City planners may use this to optimize traffic control or signage.
- Local residents gain awareness of high-risk periods, potentially improving personal safety.
    
> How did you choose which features of your chosen dataset to include or exclude from your visualization? 
I included the OCC_HOUR and INJURY_COLLISIONS columns and created a derived DAY_TYPE feature (weekday/weekend). I excluded columns like LAT_WGS84 and LONG_WGS84 because this chart focuses on temporal patterns, not spatial distribution.
    
> What ‘underwater labour’ contributed to your final data visualization product?
Effort went into data cleaning (converting YES/NO to numeric), handling missing values, and aggregating collisions by hour and day type. Additional labor included choosing colors, designing the stacked format, and tuning labels to create a visually clear and professional chart.