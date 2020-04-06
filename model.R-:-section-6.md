### Section 6: Defining the preferential sampling

If a preferential sampling behaviour should be accounted for in either commercial and/or survey data, this step constitutes a crucial part of the modelling process. As explained in the **[LGNB paper](www.google.com)**, the definition of a sampling support area (region where a sampling is more likely to occur) is important for handling the preferential sampling and is intimately related to the alpha-parameter (tells you the magnitude of the preferential sampling). 

The easiest (and quickest!) way to define the support area, is by a visual inspection of the haul positions on a map. In our example below, for example, one can see that the haul positions of the aggregated time series are located more or less consistently throughout the entire Western Baltic Sea. 

***

![SamplingStations_new](https://user-images.githubusercontent.com/31245558/78539812-757b6200-77f3-11ea-8614-7c2a5e3396de.png)

***
**Note, however, that this picture changes radically when you start looking at the hauls positions on a more refined time scale as, for example, a quarterly resolution**
![YQSamplingStations](https://user-images.githubusercontent.com/31245558/64026145-79992000-cb3e-11e9-90b7-49216fa809b8.png) 
***

The above visual inspection tells you that most of the Western Baltic Sea can be assigned as the so-called *support area*.

From this pre-defined support area, you can decide whether you want to keep it fixed throughout the whole time-series (meaning one single support area, and thus one single alpha-parameter), or if you want to assign it to the same time resolution you are interested in (meaning one support area for each time-period, and hence multiple alpha-parameters). 

This later option is particularly useful if your fishery is highly dynamic at a smaller time-frame (as the example above, where the fishery change their fishing grounds every quarter of the year).

Let's take a closer look on how these methods can be done:

***

The very first step is to create a column that tells you how you want to set-up the support area, i.e., what is used
to define the support area - we here call it as the **split_area** column.

If you are setting only one support area for the whole time-series, the easiest way to do it is by taking the Data-identifier column (*datatot$Data*) which will immediately split your data in the same levels as your identifier column. In our example here, as we are looking at both commercial and survey data together and since we are also interested in computing the preferential sampling for the survey data, we include both datasets in our split factor as shown below: 


```R
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# Section 6: Defining the support areas 
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

# To be used later in association with the alpha-parameter.


# 6.1) For single support area
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# Here the haul positions of the aggregated time-series are considered to assigne
# a unique support area for the whole time-series.
# This is the MSA (model-single-alpha) case for the preferential sampling correction method.

datatot$split_area <- ifelse(as.character(datatot$Data)=="commercial", "commercial", "survey") #Takes the haul positions of the aggregated time-series 
datatot$split_area <- as.factor(datatot$split_area) #IMPORTANT - needs to be a factor!!
# levels(datatot$split_area); levels(datatot$Data) #Check
```

The next step is to associate your identifier column to the discretized hauls (within the right row ID order), whose information are stored in the *tmp2* object. Based on your split factor, you then evaluate which hauls are associated to your spatial grid by simply taking the *table* R function as follows: 

```R
tmpOne <- tmp2; tmpOne$split <- datatot$split_area[tmp2$rowID]
SupportAreaMatrix    <- table(tmpOne$gf, tmpOne$split)
```
We now have created a *SupportAreaMatrix*, which tells you the grid ID that had a haul associated to it (>0) and those who did not (0) - this is done separately for the commercial ans survey data, see:

```R
> SupportAreaMatrix[461:471,]
     
      commercial survey
  461          7      0
  462         12      7
  463         14      1
  464         24      0
  465         23      0
  466          5     12
  467          6      1
  468          5      0
  469          5      0
  470         10      0
  471          7      0

#This tells you, for example, that your grid ID 462 had a haul associated to it 12 times, 
#whereas for the survey data this # happened for 7 hauls.
```


For the *support area*, however, we only need to know those grid ID's that had at least one haul associated to it; hence, we need to identify those rows and assign a TRUE/FALSE statement based on it's nature (TRUE=haul on grid ID; FALSE=no haul associated to any grid ID). See below:

```R
SupportAreaMatrix[]  <- SupportAreaMatrix>0
SupportAreaMatrix    <- ifelse(SupportAreaMatrix==0,FALSE,TRUE)
```

You have now accomplished the designation of a single support area. If you think, however, that  your fishery would be better described through multiple support areas, you only need to change your split factor. From our example, we have seen that the fishery changes along the different quarters, so we define a quarterly split factor as follows:

```R
# 6.2) For multiple support areas
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# Similar approach as above, but the amount of support areas will
# reflect the time-frame one is analyzing (note the difference between datatot$split_area and datatot$split_area2).
# This is the MMA (model-multiple-alphas) case for the preferential sampling correction method.

if(SUPPORT_AREA=="Several"){ # For multiple support areas
  
  datatot$split_area2 <- ifelse(as.character(datatot$Data)=="commercial", as.character(datatot$YearQuarter), "survey") #Takes the haul positions of the disaggregated time-series (e.g., monthly, quarterly,etc.)
  datatot$split_area2 <- as.factor(datatot$split_area2)
  tmpMulti <- tmp2; tmpMulti$split <- datatot$split_area2[tmp2$rowID]
  SupportAreaMatrix2 <- table(tmpMulti$gf, tmpMulti$split)
  SupportAreaMatrix2[] <- SupportAreaMatrix2>0
  SupportAreaMatrix2 <- ifelse(SupportAreaMatrix2==0,FALSE,TRUE)
}
```

Note that the only difference between the single and multiple support areas relies on how you define your *split_area* column:

```R
datatot$split_area <- ifelse(as.character(datatot$Data)=="commercial", "commercial", "survey") #For single support area
datatot$split_area2 <- ifelse(as.character(datatot$Data)=="commercial", as.character(datatot$YearQuarter), "survey") #For multiple support areas.
```

***
**Obs.: If you want define a support area that is not necessarily time-dependent but more space-dependent (e.g., you are aware of specific fishing closure areas), you will need to adapt those few code lines.** 

**The easiest way is to convert those fishing closures, for example, to shapefiles and overlap them to your spatial grid to identify those grid ID's that contains your shapefile.**
***

Here it should be stressed that the above defined support areas are very data driven. Data driven in a sense that for a particular year-quarter only one fishery could represent the data (hence only a small fraction of the study area is defined as the support area), whereas in reality multiple fishery could occur for the same time-period and which would consequently cover a much larger spatial extent to be defined as support area.

In order to not limit the interpretations of your results, you can opt for two different approaches:
* 1)Create buffer zones around the sampling stations of your time-dependent support areas; this would increase the spatial extent of your support area. Note, nevertheless, that to do so you would need to adapt the code lines to your own taste. Note also that in this case a sensitivity analysis could be done to evaluate the impact of the buffer zones on your support areas and, consequently, on your results.

* 2)Take the information of the single support area (as defined in section 6.2 in the R-script), and copy-paste to the each individual support area. This might look like a very rough way of defining the individual support areas, but it still reflects where the bulk of the catches occurred within the time-series; thus, we are sure that the data-dependent support areas are all covered by this more general support area. Yet, is should be noted that this is **not** a good approach if you are aware of any fishery restriction that would consciously limit the fishing grounds to the fishermen (as, for example, fishing closure areas)

The very last step is thus to reassign correctly those individual support areas. The following code lines shows how easily this can be done when the second approach from above is adopted:

```R
# 6.3) Setting support areas based on chosen input
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
if(INCLUDE == "commercial" & SUPPORT_AREA == "Several"){
  SupportAreaMatrix2[] <- SupportAreaMatrix[,1]
  SupportAreaMatrix <- SupportAreaMatrix2 
} else if(INCLUDE == "both" & SUPPORT_AREA == "Several"){
  SupportAreaMatrix2[,1:(ncol(SupportAreaMatrix2)-1)] <- SupportAreaMatrix[,1]
  SupportAreaMatrix <- SupportAreaMatrix2 
} else if(INCLUDE == "commercial" & SUPPORT_AREA == "One"){
  SupportAreaMatrix <- SupportAreaMatrix
} else if (INCLUDE == "both" & SUPPORT_AREA =="One"){
  SupportAreaMatrix <- SupportAreaMatrix
}

#image(gr, SupportAreaMatrix[,1]) #To see the progress..
```

***
**VERY IMPORTANT** - the haul ID from the *tmp2* object (created in the previous [section](https://github.com/mcr89/LGNB/wiki/model.R-:-section-5) needs to match to the exact same row ID from your *datatot* data frame. By dealing with so many temporary data frames, the corresponded row ID can easily be mixed up which, in turn, can change completely the spatial indexation of your haul. This, in turn, will lead to very unrealistic parameter estimates and spatial predictions.

To avoid such a mistake, the following line needs to be run as a security measure:

```R
# 6.4) Map haulid to data.frame rows 
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# VERY IMPORTANT: haulid must match with the dataframe's row number (in increasing order)
rowid <- match(as.character(tmp2$haulid),as.character(datatot$HLID))
stopifnot(all(is.finite(rowid)))
rowid <- factor(rowid)
```

**The *rowid* object will be later used in the [TMB data section](https://github.com/mcr89/LGNB/wiki/model.R:-section-7), as this security measure was applied all the way to the C++ file; believe it or not, but this can spare you a couple of days working hard in chasing for any potential error in your code lines. 
***

We are now ready to define the TMB data - let's move to the **[next section](https://github.com/mcr89/LGNB/wiki/model.R:-section-7)**