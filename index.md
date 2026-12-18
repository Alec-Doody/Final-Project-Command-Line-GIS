<h1><b>Alec Doody - Final Project</b></h1>

<h3>Command Line GIS 34:970:595</h3>
<h3>Professor Will Payne</h3>
<h3>Edward J. Bloustein School of Planning and Public Policy</h3>
<h3>Source Credits:</h3>
Port Authority of New York and New Jersey Noise Exposure Map Report: https://www.google.com/goto?url=CAESlAEBxCJF1_u3Lq6tBXGYvnP5--G-m2r6qsgu0z2fzmCqLFwydp2ojQDJ2uhkppodKWlZ54ID8wOpC_udjl5uJsQGCJ1WaiHLGj8mlJo-lZhFz1zzh49nLh6BK22NyPnDRThGcpucLVI0u9ex817QFFq7wEmdzIW7XPom0iopodgfeG-DwB-MWArm6q9HThDNf2rrpCSh&gsessionid=sGUWi3G0RPWBs0NkrXUhXTh9F2bYdUCZ7Eoga1Vz4nlsw1u83ztyOg
<br><b>WARNING: The above link downloads a PDF.</b>
<br>United States Census Variable Data: https://data.census.gov/
<br>Census TIGER Files (for tract shapes): https://www2.census.gov/geo/tiger/
<br>Flight Paths: https://www.flightradar24.com/
<br><br>



<br>
<b>Final Project Description and Dataset Overview</b><br>
This project takes various Census data variables meant to measure quality of life and analyzes them using different buffers around Newark Liberty International Airport as a method of showing if the variables are significantly higher within the range of the airport or not.<br><br>
The first datasets came from the United States Census Bureau's 2024 American Community Survey, of which I used B17001 for poverty data, B25002 for data on vacant housing units, B25003 for data on percentage of people renting their home, B15003 for education data, B25047 for data on housing units that lack plumbing, and B22003 for data on people needing food stamps. I took these for both New York and New Jersey. Each of these was in the format of a whole table with many variables, so I used a built-in Python library to extract the specific data I needed, usually the data variable and the population counted to create a percentage, although I needed to add a few rows from the table to do this for education to get everyone with a college degree. I then had to create a GEOID layer by combining state, county, and tract to be able to combine it with geometric data later, and I used the two variables to calculate proportion and CVs. No major data quality issues were present, although a few layers had many tracts with CVs over 40.<br><br>
The second dataset I used came from the Port Authority of New York and New Jersey I found on their website, which is a PDF noise report between 2019 and 2024 for Newark Airport that includes multiple noise sensitive locations that excessive takeoff noise may adversely impact. I figured that these points were relevant to my project and would be interesting to map to actual variable data. They were in a table in the original PDF, but were not downloadable by themselves so I had to manually create a CSV file and copy the data into that. From there, I used ESRI geocoding to bring them into the project, and eventually spatially joined them to the Census variable data so each point was assigned a value for each variable. The only issue with data quality was that one of the addresses was incorrect and would not geocode properly.<br><br>
The third dataset I used were two Census TIGER files for both New York and New Jersey in 2024. These added geometric shapes to join with the Census variable data I downloaded to be able to map them. I also removed any tract where the land area was 0; as a side note, I did not use geometric data where all water was excluded and only land was mapped because I was mapping tracts which are far less recognizable as geographic entities, and because I was doing buffer analysis where I figured it would look more smooth and consistent if the full buffer area was shown. I then projected this data into New Jersey State Plane and did a table join on the New York and New Jersey datasets.<br><br>
The three mile buffer was created by making a geodataframe with six points representing each runway endpoint, and then doing a three mile buffer on the layer with those points. The runway takeoff lines buffer was done by first creating the runway lines in geojson.io, in which I took a random sample of five takeoff lines from each direction of each of the two main runways, attempting to get a good and accurate spread of possible takeoff paths from the airport, and stopped mapping them when the plane reached 3,000 feet of altitude. I also created two direct lines out from each direction of the third runway approximately the same distance as the two main runway lines to get to about 3,000 feet of altitude as well; there is no way to search for specific runway takeoffs on FlightRadar24, and flights on that runway were not common enough to be able to easily find one, so I had to take a guess. I then added the geoJSON and did a half mile buffer on them. Finally, I created a ten mile buffer from the center of Newark Airport and did a difference overlay to get the opposite of the buffer shapes. I limited the data to ten miles because of file size and I believed this would be more relevant than taking the whole of both states.
<br><br>

<h3><b>Static Maps</b></h3>

<b>Noise Sensitive Locations with Different Variable Data</b>
<br>This small multiples map shows all six quality of life variables spatially joined to the noise sensitive locations.<br><br>
![All Noise Sensitive Points Shown With Different Variables](FinalProjectPointMultiples)
<br><br>

<b>Census Variables Around Newark Airport with a Three Mile Buffer</b>
<br>This small multiples map shows the measurements of the variables at different tracts around Newark Airport.<br><br>
![All Variables Shown With a 3 Mile Buffer From Newark Airport](FinalProjectBufferMultiples)
<br><br>

<h3><b>Interactive Maps</b></h3>
Each of these interactive maps has one of the measured quality of life variables with four selectable buffer options: the three mile buffer, the runway lines buffer, and the reverse of each of these. It also shows the noise sensitive points and their measurement for that variable. Each map can be displayed in its own page by clicking the link.
<br><br>

<b>Poverty Percentage Interactive Map</b><br>

<iframe src="FinalProjectM1" height="750" width="1000"></iframe>

You can explore this map as its own webpage [here](FinalProjectM1.html).
<br><br>

<b>Vacant Units Percentage Interactive Map</b><br>

<iframe src="FinalProjectM2.html" height="750" width="1000"></iframe>

You can explore this map as its own webpage [here](FinalProjectM2.html).
<br><br>

<b>Percentage of Renters Interactive Map</b><br>

<iframe src="FinalProjectM3.html" height="750" width="1000"></iframe>

You can explore this map as its own webpage [here](FinalProjectM3.html).
<br><br>

<b>College Graduate Percentage Interactive Map</b><br>

<iframe src="FinalProjectM4.html" height="750" width="1000"></iframe>

You can explore this map as its own webpage [here](FinalProjectM4.html).
<br><br>

<b>No Plumbing Percentage Interactive Map</b><br>

<iframe src="FinalProjectM5.html" height="750" width="1000"></iframe>

You can explore this map as its own webpage [here](FinalProjectM5.html).
<br><br>

<b>Percentage on Food Stamps Interactive Map</b><br>

<iframe src="FinalProjectM6.html" height="750" width="1000"></iframe>

You can explore this map as its own webpage [here](FinalProjectM6.html).
<br><br><br>

<h3><b>Significance Calculations</b></h3><br>
Each of these calculations was done by finding the total proportion of a variable inside and outside of each buffer, taking the total sample size (in this case I used number of tracts as the sample size for each tract is not given, just the total population, which I believe is an extrapolation and calculation based on a combination of other ACS surveys and not an actual sample size number. However, I believe number of tracts still works because it is a combination of the proportions from tracts inside and outside of the buffer), and running it through a two-sample proportion test calculator to see if the proportion inside the buffer is significantly greater than the proportion outside of it.
<br><br>

<b>Poverty Percentage Calculations</b><br><br>
<b>Three Mile Buffer Calculation</b>: The poverty percentage inside of the buffer is significantly greater than the percentage outside of it. With a p-value of 0.036 and a test statistic of 0.05, there is only a 3.6% chance of the proportion within the buffer being equal to or smaller than the one outside the buffer, and thus the null hypothesis can be rejected.<br>
<b>Takeoff Path Buffer Calculation</b>: The poverty percentage inside of the buffer is not significantly greater than the percentage outside of it. With a p-value of 0.289 and a test statistic of 0.05, the null hypothesis cannot be rejected.<br><br>

<b>Vacancy Percentage Calculations</b><br><br>
<b>Three Mile Buffer Calculation</b>: The percentage of vacant units inside of the buffer is not significantly greater than the percentage outside of it. With a p-value of 0.625 and a test statistic of 0.05, the null hypothesis cannot be rejected.<br>
<b>Takeoff Path Buffer Calculation</b>: The percentage of vacant units inside of the buffer is not significantly greater than the percentage outside of it. With a p-value of 0.709 and a test statistic of 0.05, the null hypothesis cannot be rejected.<br><br>

<b>Renter Percentage Calculations</b><br><br>
<b>Three Mile Buffer Calculation</b>: The percentage of renters inside of the buffer is significantly greater than the percentage outside of it. With a p-value of under 0.001 and a test statistic of 0.05, there is under a 0.1% chance of the proportion within the buffer being equal to or smaller than the one outside the buffer, and thus the null hypothesis can be rejected.<br>
<b>Takeoff Path Buffer Calculation</b>: The percentage of renters inside of the buffer is not significantly greater than the percentage outside of it. With a p-value of 0.108 and a test statistic of 0.05, the null hypothesis cannot be rejected.<br><br>

<b>College Graduate Percentage Calculations</b><br><br>
<b>Three Mile Buffer Calculation</b>: The percentage of college graduates inside of the buffer is significantly lower than the percentage outside of it. With a p-value of under 0.001 and a test statistic of 0.05, there is under a 0.1% chance of the proportion within the buffer being equal to or greater than the one outside the buffer, and thus the null hypothesis can be rejected.<br>
<b>Takeoff Path Buffer Calculation</b>: The percentage of college graduates inside of the buffer is significantly lower than the percentage outside of it. With a p-value of under 0.001 and a test statistic of 0.05, there is under a 0.1% chance of the proportion within the buffer being equal to or greater than the one outside the buffer, and thus the null hypothesis can be rejected.<br><br>

<b>No Plumbing Percentage Calculations</b><br><br>
<b>Three Mile Buffer Calculation</b>: The percentage of units without plumbing inside of the buffer is not significantly greater than the percentage outside of it. With a p-value of 0.232 and a test statistic of 0.05, the null hypothesis cannot be rejected.<br>
<b>Takeoff Path Buffer Calculation</b>: The percentage of units without plumbing inside of the buffer is not significantly greater than the percentage outside of it. With a p-value of 0.338 and a test statistic of 0.05, the null hypothesis cannot be rejected.<br><br>

<b>Food Stamps Percentage Calculations</b><br><br>
<b>Three Mile Buffer Calculation</b>: The percentage of individuals on food stamps inside of the buffer is significantly greater than the percentage outside of it. With a p-value of under 0.022 and a test statistic of 0.05, there is a 2.2% chance of the proportion within the buffer being equal to or less than the one outside the buffer, and thus the null hypothesis can be rejected.<br>
<b>Takeoff Path Buffer Calculation</b>: The percentage of individuals on food stamps inside of the buffer is not significantly greater than the percentage outside of it. With a p-value of 0.219 and a test statistic of 0.05, the null hypothesis cannot be rejected.<br><br>
