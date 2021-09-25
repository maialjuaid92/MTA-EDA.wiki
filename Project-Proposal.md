## Introduction
New York Metropolitan Transportation Authority is planning on providing cellular coverage in stations and lines underground. MTA initiated contracts with the largest network providers in the nation to start this project.
### Question/need:
One of the largest network provider in the nation is working with MTA in the project of providing cellular coverage underground and in each subway station. The goal of the analysis is to determine which station/line should be prioritized to start implementation of coverage depending on different factors including competitors coverage (already covered stations/lines)
### Data Description
Two of the Metropolitan Transportation Authority publicly available datasets will be used in this project (MTA turnstile dataset and MTA Wi-Fi Locations dataset). Data is available on [MTA Turnstile Data](http://web.mta.info/developers/turnstile.html) and [MTA Wi-Fi Locations Data](https://data.ny.gov/Transportation/MTA-Wi-Fi-Locations/pwa9-tmie). 
The individual sample/unit of analysis in this project is the stations and lines available in both datasets. The features that I expect to work with is the number entries for each station, number of exists for each station as well as availability of cellular coverage in each station and line.
### Tools
The first tool that I will be using is to import all the datasets into SQL database and join all tables then import these datasets using SQLAlchemy to query the database in Python. Pandas will be mainly used in cleaning datasets such as handling missing values, column names, station names manipulations to make sure that my two datasets match and to also aggregation and creation of new columns needed for the analysis and visualization. For the visualization part, I will use matplotlib and seaborn libraries and I will also try to use more advanced libraries such as Bokeh or Plotly.



