### Section 2: Load data files & packages

This section is fairly short; it is basically about importing the datasets and loading the R packages that will be used along the script. We start by loading all R packages and helper functions.


````R
# 2.1) Load helper functions and R libraries
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
source("utilities.R")

#devtools::install_github("kaskr/gridConstruct",subdir="gridConstruct")#To install the gridConstruct package

mLoad(raster,rgeos,maptools,maps,data.table,dplyr,TMB,sp,
      DATRAS,gridConstruct,rgdal,geosphere,devtools,plyr,fields,forcats)
````

The script starts by sourcing a bunch of helper functions summarized in the *utilities.R* script, including the *mload* function that allows to load multiple packages at the same time; thus saving some code lines.

***
>**NOTE: It is important to install the *gridConstruct* package beforehand, as it will be used in [section 4: Grid building](https://github.com/mcr89/LGNB/wiki/model.R-:-section-4)**
***


We then load the commercial and survey data, and do some basic data filtering/manipulation.


````R
# 2.2.1) Load commercial fisheries data (fishery-depedent)
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
comFULL <- readRDS("commercial.rds")
comFULL$stock <- ifelse(comFULL$Area=="21","KAT","WBS") #Setting stock based on ICES area (KAT=21, WBS=22-24)


# Subset data for a particular stock and/or time frame
commercial <- subset(comFULL, stock == STOCK  & Year %in% c(2015:2016))


# Drop unused factor levels
commercial[,c("Month","Year","Quarter","Area","Sediment","Metiers","Data","Haul_ID","TimeYear","VE_LENcat")] <- lapply(commercial[,c("Month","Year","Quarter","Area","Sediment","Metiers","Data","Haul_ID","TimeYear","VE_LENcat")], factor)



# 2.2.2) Load scientific survey data (Fishery-indepdendent)
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
survey <- readRDS("survey.rds")
survey$stock <- ifelse(survey$Area=="21","KAT","WBS") #Setting stock based on ICES area (KAT=21, WBS=22-24)


# Subset data for a particular stock and/or time frame
survey <- filter(survey, stock == STOCK  & Year %in% c(2015:2016))


# Drop unused factor levels
survey[,c("Haul_ID","Month","Year","Quarter","Area","Data","TimeYear","Sediment")] <- lapply(survey[,c("Haul_ID","Month","Year","Quarter","Area","Data","TimeYear","Sediment")], factor)

````
For convenience, for the present example the dataset was subsetted only for the 2015-2016 period; yet, the whole dataset provides a time-series from 2005-2016.

As you can see from the datasets, both have columns related to numbers-at-age (Age_0-Age_8) and numbers-at-size (SG_1-SG_14), but you do not necessarily need to have those two together in the same data frame. 

Also, some intrinsic differences between both datasets stands out when you look more closely. For example, the commercial data includes two columns that are not present in the survey, namely the vessel length in categories (VE_LENcat), and the Métiers. 

If you have not cleaned and conducted a data exploration analysis (DEA), this is where you would do it! Note that this is a **MUST**, as you may have hauls on land, unrealistic catches, unrealistic haul durations, etc.

In the data example used here, we already ensured that they were cleaned beforehand and ensured that some of their column names are standardized between both datasets.


Now that we have imported all our data files, it is time to move to **[section 3](https://github.com/mcr89/LGNB/wiki/model.R-:-section-3)**, where we will bind those files into a single dataset.