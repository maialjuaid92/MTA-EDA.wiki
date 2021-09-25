## Introduction
New York Metropolitan Transportation Authority is planning on providing cellular coverage in stations and lines underground. MTA initiated contracts with the largest network providers in the nation to start this project.
### Question/need:
T-Mobile, the second largest wireless carrier in the United States with over 60 million subscribers as of 2016. T-Mobile provides voice and data services across the entire nation.
T-Mobile is working with MTA in the project of providing cellular coverage underground and in each subway station. T-Mobile approached me to help with a specific need regarding the project with MTA. They need to determine which station/line should be prioritized to start implementation of coverage depending on different factors such as competitors coverage (already covered stations/lines) and traffic heaviness in stations/lines. This analysis will provide information regarding the busyness and whether coverage is available in these stations or not. We will also look into competitors coverage through out the stations as a factor for our analysis. Then, we will give recommendation based on this analysis on where to start implementation of this project. 
### Data Description
Two of the Metropolitan Transportation Authority publicly available datasets will be used in this project (MTA turnstile dataset and MTA Wi-Fi Locations dataset). Data is available on [MTA Turnstile Data](http://web.mta.info/developers/turnstile.html) and [MTA Wi-Fi Locations Data](https://data.ny.gov/Transportation/MTA-Wi-Fi-Locations/pwa9-tmie). We will use a 4-months worth of data from September to December, 2017.
The individual sample/unit of analysis in this project is the stations and lines available in both datasets. The features that I expect to work with is the number entries for each station, number of exists for each station as well as availability of cellular coverage in each station and line by the four network providers.
### Tools
The first tool that I will be using is to import all the datasets into SQL database and join all tables then import these datasets using SQLAlchemy to query the database in Python. Pandas will be mainly used in cleaning datasets such as handling missing values, column names, station names manipulations to make sure that my two datasets match and to also aggregation and creation of new columns needed for the analysis and visualization. For the visualization part, I will use matplotlib and seaborn libraries and I will also try to use more advanced libraries such as Bokeh or Plotly.



