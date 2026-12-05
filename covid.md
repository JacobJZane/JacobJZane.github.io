
[Home](index.html) | [About](about.html) | [Resume](resume.html) | [Kilauea](kilauea.html) | [COVID-19](covid.html) | [Wildfires](wildfire.html) | [Lake District](lakedistrict.html)

---

# COVID-19 Case Rates by ZIP Code, New York City, 2020

**Tools:** ArcGIS Pro

**Completed:** September 2026

![COVID-19 case rates by ZIP Code in New York City](images/COVID19_Rates_By_Zipcode_Jacob_Zane.png.png)

## The question

How did COVID-19 case rates vary between ZIP codes throughout New York City in 2020, and which areas experienced higher reported rates?

## Data

I used COVID-19 case rate data published by the New York City Department of Health and Mental Hygiene in 2020, along with geographic boundary data from the U.S. Census Bureau. The data represents reported COVID-19 case rates across different ZIP code areas throughout New York City.

**Sources:**

- COVID-19 Case Rates by ZIP Code, NYC Department of Health and Mental Hygiene, 2020. https://github.com/nychealth/coronavirus-data/blob/master/trends/caserate-by-modzcta.csv
- ZIP Code Tabulation Area Boundaries, U.S. Census Bureau. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html

## Method

I used ArcGIS Pro to create a choropleth map displaying COVID-19 case rates across New York City ZIP code areas. After combining the geographic boundaries with the COVID-19 data, I classified the case rates into five categories and assigned different colors to represent their values. This allows viewers to identify areas with relatively higher and lower reported case rates.

## A design choice I made and why

I used a graduated color scheme ranging from yellow to red, with yellow representing the lowest case rates and red representing the highest. I chose this because the progression in colors makes differences between areas easier to recognize. I also included a legend, scale bar, and north arrow so the map could be understood without additional explanation.

## A limitation of this map

The map only represents reported COVID-19 case rates and does not account for people who were infected but never tested or reported. It also does not explain why certain ZIP codes experienced higher rates. Factors such as population density, access to healthcare, and testing availability may have influenced the patterns shown.

## What I would do differently

If I were to improve this map, I would incorporate additional demographic information, such as population density, age distribution, and access to healthcare facilities. Although the map identifies which ZIP codes experienced higher case rates, it does not explain why those differences occurred. Including additional variables would help identify potential relationships between community characteristics and COVID-19 case rates. This would make the map more useful for public health planning and emergency management by providing additional context for the geographic patterns.

---

[Back to all projects](index.html)
