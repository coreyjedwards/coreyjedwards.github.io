[Home](index.html) | [About](about.html) | [Resume](resume.html) |
[outbreaks](outbreaks.html) | [kilauea](kilauea.html) |
[shrimp](shrimp.html) | [fells](fells.html)

---

# [Sustainable Shrimp Farms: This map shows the most suitable locations for Shrimp farms in the Gulf of Nicoya, Costa Rica. This map puts into factors the slope grade, distance to roads, distance to rivers, distance to saline water, and What the land is currently used for. All this put together to find the 5 best spots to have a sustainable shrimp farm, the five spots are displayed as the black areas.]

**Tools:** [ArcGIS Pro, ArcGIS Online, QGIS, Excel]

**Completed:** [October, 2026]

![This map shows the most suitable locations for Shrimp farms in the Gulf of Nicoya, Costa Rica. This map puts into factors the slope grade, distance to roads, distance to rivers, distance to saline water, and What the land is currently used for. All this put together to find the 5 best spots to have a sustainable shrimp farm, the five spots are displayed as the black areas.](images/sustainable_shrimp_farms_layout.png)

## The question
[Where are the best places for new sustainable shrimp farms in the Gulf of Nicoya, Costa Rica?]

## Data
[Land cover (2023) comes from the Sentinel-2 10m Land Use/Land Cover Time Series by Esri and Impact Observatory, in ArcGIS Living Atlas. Roads and rivers come from OpenStreetMap through Geofabrik, and slope comes from the ArcGIS Living Atlas Terrain image service. I got the data in the ShrimpFarm project package from my GIS lab, which included distance rasters derived from these sources.]

## Method
[In ArcGIS Pro, I used Reclassify to score distance to salt water, rivers, and roads, plus slope and land cover, from 1 to 10, with mangroves and built areas set to NoData. I then used Raster Calculator to weight and add the scores for salt water (4), rivers (3), slope (2), land cover (1), and roads (1). Last, I used Locate Regions to select five sites totaling 3,000 hectares and at least 5 kilometers apart.]

## A design choice I made and why
[I showed rivers in blue and roads in gray over the suitability colors and marked the five sites in black. This helps readers see each site's access to rivers and roads without the sites blending into the red-to-green scale.]

## A limitation of this map
[This map cannot tell the reader whether a site is legally available, protected, or affordable. It also does not measure water quality or flood risk, so each site would need a field check.]

## What I would do differently
[One thing I would change is how small I made the description compared to the north arrow and scale.]

---

[Back to all projects](index.html)
