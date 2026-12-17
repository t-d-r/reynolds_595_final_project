## South Philly Parcels 2015-2025

Tiergan Reynolds, Command-Line GIS, Fall 2026

This final project shows changes in land value in parcels in South Philadelphia, covering the years 2015-2025. Originally, I had hoped to show changes to properties for a longer period, from 2000 but data limitations, which are discussed further below prevented that. That pivoted the analysis from just the Sports Complex Special Services District (outlined in black in inset maps below) to South Philadelphia more broadly. 

<div style="width: 100vw; position: relative; left: 50%; right: 50%; margin-left: -50vw; margin-right: -50vw; padding: 0 20px; box-sizing: border-box;">
  <iframe src="./map.html" style="width: 100%; height: 85vh; border: 1px solid #ccc; border-radius: 6px; display: block;"></iframe>
</div>

You can also view the map as its own web page [here](map.html)

### Static Maps of Demographics
![Map of the % White Alone in Philadelphia 2020-2024, with an inset for the SCSSD](white_alone_2024.png)

![Map of the % Owner-Occupied in Philadelphia 2020-2024, with an inset for the SCSSD](owner_occupied2024.png)

![Map of Median Household Income 2020-2024, with an inset for the SCSSD](white_alone_2024.png)

### Data Discussion

#### From the City of Philadelphia: <br>
[**Office of Property Assessment's Property Assessments and History**](https://opendataphilly.org/datasets/philadelphia-properties-and-assessment-history/) <br>
Two datasets were used, a tabular property assessment history and a spatial dataset, that was available as a GeoJSON. Both are updated nightly. The property assessment history contained only the assessed value, year of assessment, and taxable and exempt building and land, and a parcel number. The spatial data provided only the most recent assessment but was much richer, including year property was built, zoning, and building and category codes that provided insight into the type of property. <br>
The assessment history was merged with properties using the shared parcel number column, creating separate datasets for each year, beginning in 2015, which is the oldest digitized assessment records. However, the properties data were points, which limited the usefulness of mapping, particularly given the number of very large parcels that make up the stadium district, Navy Yard, PhilaPort, and the former oil refinery. Thus, polygon data in the form of tax parcels was required. <br>
[**Department of Records' Tax Parcels**](https://opendataphilly.org/datasets/department-of-records-property-parcels/) <br>
Parcels data is updated weekly, and contained both active and inactive parcels, including the date of activation and deactivation. This allowed me to filter the parcels to create layers by year that were an accurate spatial representation, even for parcels that had become inactive or were split, merged or otherwise changed at some point between 2015 and 2025. The parcels data contained a parcel identification number, which was also present in the point properties data, allowing for a merge. The original workflow included a spatial join between the points and polygons but that was problematic, joining using contains did not catch properties located on the edges of parcels, and a broader intersects approach was incongruent with the row homes as property points would get misassigned to shared wall neighbors. <br>
There are "holes" in the parcels that I believe stem from a few factors: the number of properties/parcels owned by various governmental entities since the gaps are not present in residential areas, and partially from poor data quality, as none of the data I used from the city followed "best practices": metadata hadn't been updated in years and was missing field descriptions and sometimes whole columns. I haven't worked with data from Philly's portal before so I'm not sure how good it is, or if it was some user error on my part. <br>
[**Commerce Department's Business Improvement Districts**](https://opendataphilly.org/datasets/business-improvement-districts/) <br>
I used this just to extract the boundary of the SCSSD, my original study area. It was a point in time mapping in 2024, however I know the boundaries I needed have been stable for 25 years so it was not out of date. <br>  
[**Department of Planning and Development's Planning Districts**](https://opendataphilly.org/datasets/planning-districts/) <br>
When I realized I needed to expand my study area, I looked for data that was plausible for a large neigborhood-esque scale, as Philadelphia does not have default subdivisions like say boroughs of New York City. There is neighborhoods data but it is patchwork and did not contain data for South Philly. I chose to use planning districts rather than wards or city council districts becuase I felt it was a better reflection of delineations of neighborhood character. Additionally, the planning districts are much mor recent, having been created as part of the master plan writing process in 2012. The Lower South district which covers the majority of the study area was extracted, then overlayed with the SCSSD boundaries and then dissolved to create a single polygon. That polygon was then used to clip the properties and parcels down form the whole city. <br>
#### From the Census: <br>
[**ACS 5-year estimates** (accessed via API)](https://www.census.gov/programs-surveys/acs/data/data-via-api.html) <br>
Demographic variables were selected to give context to the city, and to show how the residential parts of the study area compare to the city at large. Estimates for 2020-2024 at the block group level were accessed via the census API and joined to the block group boundaries below. CVs were calculated and records with CVs above 40 were deemed unreliable. The results are shown in the static maps with insets above. The inset shows the SCSSD rather than the study area as a whole becuse the SCSSD is the primary residential development and the spread of the rest of the populated areas was very large making an unzoomed inset not possible. 
#### From IPUMS NHGIS: <br>
[**2020 Census Block Group Boundaries**](https://www.nhgis.org/) <br>
 
