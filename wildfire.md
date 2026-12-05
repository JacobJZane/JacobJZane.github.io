
[Home](index.html) | [About](about.html) | [Resume](resume.html) | [Kilauea](kilauea.html) | [COVID-19](covid.html) | [Wildfires](wildfire.html) | [Lake District](lakedistrict.html)

---

# U.S. Wildfire Activity and Emergency Impacts Dashboard

**Tools:** ArcGIS Online, ArcGIS Dashboards, Arcade, HTML

**Completed:** December 2026

![U.S. Wildfire Dashboard showing fire locations, containment levels, acreage, and reported impacts](images/Wildfire_Dashboard.png)

## The question

How are wildfires distributed across the United States, and how can real-time geographic data help emergency managers monitor fire activity, containment levels, and impacts on surrounding communities?

## Data

I used the USA Current Wildfires feature service provided by the U.S. Department of the Interior, Office of Wildland Fire. Wildfire incident locations and information were sourced from the Integrated Reporting of Wildland-Fire Information (IRWIN), while wildfire perimeter data came from the National Interagency Fire Center (NIFC). The data was accessed through an ArcGIS REST API and configured to refresh every 15 minutes.

**Sources:**

- USA Current Wildfires, U.S. Department of the Interior, Office of Wildland Fire. https://services9.arcgis.com/RHVPKKiFTONKtxq3/arcgis/rest/services/USA_Wildfires_v1/FeatureServer
- Integrated Reporting of Wildland-Fire Information (IRWIN), wildfire incident data. https://www.doi.gov/wildlandfire
- National Interagency Fire Center (NIFC), wildfire perimeter data. https://www.nifc.gov/
- Human Geography Dark Map, Esri and contributing data providers. https://www.arcgis.com/

## Method

I created a web map in ArcGIS Online and connected it to the USA Current Wildfires feature service through its REST API. I added the Current Incidents and Current Perimeters layers, configured them to refresh every 15 minutes, and selected the Human Geography Dark Map basemap. I customized the incident pop-ups to display relevant information such as daily acreage, containment percentages, fire causes, and incident management organizations. I then used ArcGIS Dashboards to build an interactive display with an incident list and indicators showing the total number of fires, fires with less than 10% containment, injuries, and destroyed residences. Finally, I used Arcade expressions to estimate total burned acreage from daily acreage and fire age, along with HTML formatting to make important information easier to identify.

## A design choice I made and why

I used a dark basemap and contrasting fire symbols to make wildfire locations stand out against the background. I also positioned the incident list on the left side of the dashboard and the summary indicators on the right. This allows viewers to examine individual incidents while still seeing the overall wildfire situation. I used red highlights to emphasize estimated burned acreage because this is important information for understanding the potential severity of an incident. My goal was to make the dashboard easy to interpret without overwhelming viewers with unnecessary information.

## A limitation of this map

Although the dashboard uses frequently updated wildfire information, it is dependent on the accuracy and availability of the underlying data service. Incident locations, containment percentages, and reported impacts can change rapidly, meaning the information may not always reflect conditions on the ground. Additionally, the estimated total acreage calculated using daily acreage and fire age is only an approximation and may not represent the actual area burned because wildfire growth is not constant.

## What I would do differently

If I were to improve this dashboard, I would incorporate evacuation zones, population density, and critical infrastructure locations to better identify communities at risk. While the current dashboard provides useful information about active incidents, it does not fully explain how those fires could affect nearby populations. I would also improve the acreage calculation by using reported cumulative burned acreage rather than estimating it from daily acreage and fire age. These changes would make the dashboard more useful for emergency managers responsible for evaluating threats, prioritizing resources, and coordinating emergency response operations.

---

[Back to all projects](index.html)

