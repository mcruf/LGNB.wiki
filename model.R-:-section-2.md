### Section 2: Load data files & packages

This section is fairly short; it is basically about importing the datasets and loading the R packages that will be used along the script. 


````R
# 2.1) Load helper functions and R libraries
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
source("utilities.R")

#devtools::install_github("kaskr/gridConstruct",subdir="gridConstruct")#To install the gridConstruct package

mLoad(raster,rgeos,maptools,maps,data.table,dplyr,TMB,sp,
      DATRAS,gridConstruct,rgdal,geosphere,devtools,plyr,fields,forcats)
````

We start by sourcing a bunch of helper functions that will be used along the model script (all functions are summarized in the *utilities.R* script). This  includes the *mload* function that allows to load multiple packages at the same time, and hence saves us some code lines.

***
>**NOTE: It is important to install all the above packages before running the *mload* function. Also, make sure that you install the *gridConstruct* package via the gitHub repository highlighted above, as it will be used in [section 4: Grid building](https://github.com/mcr89/LGNB/wiki/model.R-:-section-4)**
***


We then load the commercial and survey data, and do some basic data filtering/manipulation.


````R
# 2.2.1) Load commercial fisheries data (fishery-depedent)
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
comFULL <- readRDS("C:/Users/mruf/Documents/LGNB/Data/commercial.rds")
comFULL$stock <- ifelse(comFULL$Area=="21","KAT","WBS")


# Subset data for a particular stock
commercial <- if(RESPONSE == "Cohort"){ #Subsetting when response is on a cohort level also subsets the data automatically for the time-period related to the yearclass being analyzed
                  t <- as.numeric(as.character(comFULL$Year))
                  tmax <- as.factor(max(t))
                  
                  yearclass <- as.numeric(as.character(YEARCLASS))
                  tperiod <- as.factor(c(yearclass:as.numeric(as.character(tmax))))
                
                  subset(comFULL, stock == STOCK & Year %in% tperiod) #Setting stock based on ICES area (KAT=21, WBS=22-24)
            } else{
                  subset(comFULL, stock == STOCK)
                  }


# Drop unused factor levels
commercial[,c("Month","Year","Quarter","Area","metiers","Data","HAULID","VESSELID","TimeYear")] <- lapply(commercial[,c("Month","Year","Quarter","Area","metiers","Data","HAULID","VESSELID","TimeYear")], factor)


# Set haulduration to 1 (ensures that no offset is accounted in the commercial data,as the hauls are discretized)
commercial$haulduration_hours <- 1 #Note: log(1)=0!


# Create a fake "Age_0" column - for consistency when applying the model on a cohort-basis
commercial$Age_0 <- NA


# 2.2.2) Load scientific survey data (Fishery-indepdendent)
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
survey <- readRDS("C:/Users/mruf/Documents/LGNB/Data/survey.rds")
survey$stock <- ifelse(survey$Area=="21","KAT","WBS") #Setting stock based on ICES area (KAT=21, WBS=22-24)


# Subset data for a particular stock
survey <- if(RESPONSE == "Cohort"){
                    t <- as.numeric(as.character(survey$Year))
                 tmax <- max(t)
   
            yearclass <- as.numeric(as.character(YEARCLASS))
              tperiod <- as.factor(c(yearclass:tmax))
  
              subset(survey, stock == STOCK & Year %in% tperiod) #Setting stock based on ICES area (KAT=21, WBS=22-24)
          } else{
              
              subset(survey, stock == STOCK)
          }


# Drop unused factor levels
survey[,c("Haul_ID","Month","Year","Quarter","Area","Data","TimeYear","Sediment")] <- lapply(survey[,c("Haul_ID","Month","Year","Quarter","Area","Data","TimeYear","Sediment")], factor)

````

As you can see from the datasets, both have columns related to numbers-at-age (Age_0-Age_8) and numbers-at-size (SG_1-SG_14). However, there is no need of having these two information together in the same data frame, especially because it is likely that you have access to one of these two.

Also, some intrinsic differences between both datasets stands out when you look more closely. For example, the commercial data includes two columns that are not present in the survey, namely the vessel ID and the Métiers. 

If you have not cleaned and conducted a data exploration analysis (DEA), this is where you would do it! Note that this is a **MUST**, as you may have hauls on land, unrealistic catches, unrealistic haul durations, etc.

In the data example used here, we already ensured that they were cleaned beforehand and ensured that some of their column names are standardized between both datasets.


Now that we have imported all our data files, it is time to move to **[section 3](https://github.com/mcr89/LGNB/wiki/model.R-:-section-3)**, where we will bind those files into a single dataset.