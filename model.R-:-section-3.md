### Section 3: Binding data

In order to be able to use the LGNB model on an integrated mode, i.e., applied on commercial and survey data simultaneously, it is of utmost importance to bind both datasets into a single data frame. 

You could  skip this step if you were interested in applying the model solely on commercial or survey data; nevertheless, this would require major adaptations along the script and we therefore recommend following this section thoroughly even if you are using only one data type.

***
> **Note**: The way the data will be combined depends on the response variable you have specified in section 1. 

> * If your response variable is on an AgeGroup/SizeGroup level, you will first need to ensure that some key columns between both datasets have the same name; Very often your dataset will have different column names for the same variable, and thus columns that are common between the datasets will need to have their names standardized. This includes, for example, long/lat, haul duration,....*

> * If your response variable is on a cohort level, you will first need to apply some helper functions to ensure that both datasets have the same time-levels; you will then be able to extract your desired cohort for both datasets and ultimately bind them into a single data frame. Note that here you will also need to standardized the names of some key columns between both dataset.  

**OBS.: If you, instead, chose your response variable as *Ntot*, you will need to adapt this section accordingly.** 
***

Even though the whole section is built in a fairly big if-else statement, we will go step-by-step through the statement for a better understanding of what is being done.


````R

#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# Section 3: Binding survey and commercial data files
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

# 3.1.1) Cohort-basis
#~~~~~~~~~~~~~~~~~~~~~
# First we need to create a dataframe in such way that both datasets have the same timelevels;
# This is VERY important, as uneven timelevels will cause problems for the AR1 process.

if(RESPONSE == "Cohort"){
  df_cohort  <- extractCohortLevels(commercial,survey,yearclass = as.numeric(YEARCLASS)) #Df with equal time-steps
  NageGroup  <- length(grep("Age_", names(commercial), value = TRUE))
  tim        <- (as.numeric(YEARCLASS) + NageGroup)-1 #
  df_cohort  <- subset(df_cohort, Year %in% c(YEARCLASS:tim))
  
  cohort_com <- extract_cohort_quarter(commercial,df_cohort) #Extract cohort for commercial data
  cohort_sur <- extract_cohort_quarter(survey,df_cohort) #Extract cohort for survey data
  
  cohort_com <- transform(cohort_com, HLID=HAULID, HaulDur=haulduration_hours)
  cohort_sur <- transform(cohort_sur, latStart=lat, lonStart=lon, latEnd=lat, lonEnd=lon, HLID=Haul_ID)
 
````

The if-else statement starts first by the cohort-level response variable (in case you chose this option). Here we make use of the *extractCohortLevels* helper function (refer to the *[utilities.R](https://github.com/mcr89/LGNB/tree/master/R)* script), which will ensure that both commercial and survey data set have the same time levels. 


***
**NOTE: The *extractCohortLevels* function was built in such way that the information is set on a Year-Quarter level, as initially we were interested in following cohorts on a Year-Quarter basis. If you want follow your cohort on a different time level, say on a yearly or monthly basis, then you will need to adapt the *extractCohortLevels* function in the *utilities.R* script accordingly!**

**Note also that in cases where one dataset has a particular time level, say, Year 2008 Quarter 3, but the other doesn't, the function will ensure that this level will be included (but in this case it will be an empty time level).**
***


The **yearclass** argument in the function is taken from the inputs you specified in section 1. So from our data example, assuming that we have hypothetically chosen the 2005 yearclass for our cohort and knowing that the last year for which we have data is 2016, the final *df_cohort* data frame will be composed by all the time levels from 2005-Q1 all the way up to 2016-Q4.

Having prepared this dummy data frame, you will then be able to apply the *extract_cohort_quarter* function which, as it says by itself, ensures that you get Numbers-at-YearQuarter cohort. Note that once having applied this function, your new data frame (either cohort_com or cohort_sur) will now have 2 extra columns, namely: *Response* and *Cohort*. The response column relates to the column that will be later used as the response variable; it represents thus the numbers of individuals on a YearQuarter basis (for the cohort you chose). The second column is just an identifier to ease your understanding on which age group is being anaylzed for a particular time step. For example, if you run

````R
 tail(cohort_com)
````

you will see that we are now into the Year 2016, Quarter 4, and Age group 1. Compare now your *Response* column against your *Age_1* column. See, the numbers are the same, this means that everything is correct, i.e., we are following the correct cohort. 


You should definitively run those lines individually to see what each line is doing; this will provide you a better overview of what is being done!

***
> **Very important**: the helper functions *extractCohortLevels* and *extract_cohort_quarter* were built in such way that the same column names of the commercial/survey data is used. So, if in your own data your age-specific columns are named other than "Age_5", "Age_3", etc., the functions won't work properly. It is therefore recommend that you should either standardize your column names to the same standards as in this example here, or eventually adapt those helper functions to your own taste.
***


Now, in case you chose your response variable either on an AgeGroup or SizeGroup level, the data binding process is way shorter and follows a similar process in both cases. Look:


````R

  # 3.1.2) AgeGroup-basis
  #~~~~~~~~~~~~~~~~~~~~~~~~
} else if (RESPONSE == "AgeGroup"){
  age_com   <- transform(commercial, HLID=HAULID, HaulDur=haulduration_hours)
  age_sur   <- transform(survey, latStart=lat, lonStart=lon, latEnd=lat, lonEnd=lon,HLID=Haul_ID)
 
  
  
  # 3.1.3) SizeGroup-basis
  #~~~~~~~~~~~~~~~~~~~~~~~~
} else if(RESPONSE == "SizeGroup"){
 size_com <- transform(commercial, HLID=HAULID, HaulDur=haulduration_hours)
  size_sur <- transform(survey, latStart=lat, lonStart=lon, latEnd=lat, lonEnd=lon,HLID=Haul_ID) 
}

````

Here you can see that the same process is being applied for either case (AgeGroup/SizeGroup) and data type (Commercial/Survey). Similar process was done for the cohort related response variable, were we need to ensure that key columns that will be used in the model have the **SAME** name between both datasets. In our example here, this included the following columns with different names between the commercial and survey data: haul id (set to *HLID* for both), haul duration (set to *HaulDur* for both); in the case of the commercial data, we standardized the haul duration column to the same name as in the survey data (set to *HaulDur*). Similarly, for the survey data we had to include starting and ending lon/lat, to correspond to the same name as in the commercial data (set to *lat/lonStart, lat/lonEnd*). This later step is important, because even though survey data is regarded as a point-referenced data (opposed to the commercial data, which are treated as a line transect!), we need to have those columns in order to ensure a correct haul discretization in the next section.

Now that we have arranged the data properly, we are ready to bind them into a single data frame by using the *mybind* helper function. 


````R

# 3.4) Bind both datasets into a single data frame
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
if(RESPONSE == "Cohort" & DATA =="both"){
  datatot <- mybind(cohort_com, cohort_sur)
} else if(RESPONSE == "Cohort" & DATA == "survey"){
  datatot <- cohort_sur
} else if(RESPONSE == "Cohort" & DATA == "commercial"){
  datatot <- cohort_com
} else if (RESPONSE == "AgeGroup" & DATA == "both"){
  datatot <- mybind(age_com, age_sur)
} else if (RESPONSE == "AgeGroup" & DATA == "survey") {
  datatot <- age_sur
} else if (RESPONSE == "AgeGroup" & DATA == "commercial"){
  datatot <- age_com
} else if (RESPONSE == "SizeGroup" & DATA == "both"){
  datatot <- mybind(size_com, size_sur)
} else if (RESPONSE == "SizeGroup" & DATA == "survey"){
  datatot <- size_sur
} else if(RESPONSE == "SizeGroup" & DATA == "commercial")
  datatot <- size_com

````
As you can see here, the binding of both datasets depends on your response variable and whether you are interested in running the model separately for each data type, or jointly. Note that the *mybind* helper function uses as input your standardized data frames created in 3.1.1-3.1.3.

Having merged the data frames, the response variable for either SizeGroup or AgeGroup needs to be defined.
To do so, the default age or size group specified in [Section 1](https://github.com/mcr89/ComSur_model/wiki/model.R-:-section-1) will be used. Remember that your response variable is automatically defined when applying the model on a cohort-level (see section 3.1.1).

Now let's have a look into the script:

````R
# 3.3) Define response variable for model applied on AgeGroup our SizeGroup basis
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

# 3.3.1) For AgeGroups
#~~~~~~~~~~~~~~~~~~~~~~
if(RESPONSE == "AgeGroup"){
  if(AGE == "A0"){
    datatot$Response <- as.numeric(paste(datatot$Age_0))
  } else if(AGE == "A1"){
    datatot$Response <- as.numeric(paste(datatot$Age_1))
  } else if (AGE == "A2") {
    datatot$Response <- as.numeric(paste(datatot$Age_2))
  } else if (AGE == "A3"){
    datatot$Response <- as.numeric(paste(datatot$Age_3))
  } else if (AGE == "A4"){
    datatot$Response <- as.numeric(paste(datatot$Age_4))
  } else if (AGE == "A5"){
    datatot$Response <- as.numeric(paste(datatot$Age_5))  
  } else if (AGE == "A6"){
    datatot$Response <- as.numeric(paste(datatot$Age_6))
  } else if (AGE == "A7"){
    datatot$Response <- as.numeric(paste(datatot$Age_7))
  } else if (AGE == "A8"){
    datatot$Response <- as.numeric(paste(datatot$Age_8))
  }
}


# 3.3.2) For SizeGroups
#~~~~~~~~~~~~~~~~~~~~~~~
if(RESPONSE == "SizeGroup"){
  if(SIZE == "S1"){
    datatot$Response <- as.numeric(paste(datatot$SG_1))
  } else if (SIZE == "S2") {
    datatot$Response <- as.numeric(paste(datatot$SG_2))
  } else if (SIZE == "S3"){
    datatot$Response <- as.numeric(paste(datatot$SG_3))
  } else if (SIZE == "S4"){
    datatot$Response <- as.numeric(paste(datatot$SG_4))
  } else if (SIZE == "S5"){
    datatot$Response <- as.numeric(paste(datatot$SG_5))  
  } else if (SIZE == "S6"){
    datatot$Response <- as.numeric(paste(datatot$SG_6))
  } else if (SIZE == "S7"){
    datatot$Response <- as.numeric(paste(datatot$SG_7))
  } else if (SIZE == "S8"){
    datatot$Response <- as.numeric(paste(datatot$SG_8))
  } else if (SIZE == "S9"){
    datatot$Response <- as.numeric(paste(datatot$SG_9))
  } else if (SIZE == "S10"){
    datatot$Response <- as.numeric(paste(datatot$SG_10))
  } else if (SIZE == "S11"){
    datatot$Response <- as.numeric(paste(datatot$SG_11))
  } else if (SIZE == "S12"){
    datatot$Response <- as.numeric(paste(datatot$SG_12))
  } else if (SIZE == "S13"){
    datatot$Response <- as.numeric(paste(datatot$SG_13))
  } else if (SIZE =="S14"){
    datatot$Response <- as.numeric(paste(datatot$SG_14))
  }
}

````

If you are using as a response variable *Ntot*, remember to include an extra line in either the age or size-defined response variable. Moreover, bear in mind that the amount of age and size-groups shown here were applicable for the Western Baltic and Kattegat cod; Yet, it is very likely that you will need to adapt these lines according to your own data structure and case study!

Now that you have made those adjustments and run these few lines, you only need to define equally time-spaced intervals.
This is **VERY important** for the AR-1 process, and omission of this step will likely result in model problems. Hence, to avoid any potential pitfall, just run the following command lines:


````R

# 3.4) Create equally time spaced intervals - VERY important for the AR1 process
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
datatot$Year <- as.numeric(as.character(datatot$Year))


if(TIME=="YearMonth"){
  
  timeLevels <- as.vector(t(outer(min(datatot$Year):max(datatot$Year), 1:12, paste)))
  datatot$YearMonth <- factor(paste(datatot$Year, datatot$Month), levels=timeLevels)
  
} else if(TIME=="YearQuarter"){
  timeLevels <- as.vector(t(outer(min(datatot$Year):max(datatot$Year), 1:4, paste)))
  datatot$YearQuarter <- factor(paste(datatot$Year, datatot$Quarter), levels=timeLevels)
  
} 

````

**OBS.: If you defined another time resolution other than the standard ones provided in the script, remember to adjust the the above lines accordingly.** 
***
So, let's move on to **[Section 4](https://github.com/mcr89/LGNB/wiki/model.R-:-section-4)**.