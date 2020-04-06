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
Let's see now how to define the sampling support area.

***

The very first step is to create a column that tells you how you want to set-up the support area, i.e., what is used
to define the support area - we here call it as the **split_area** column.

The easiest way to do it is by taking the Data-identifier column (*datatot$Data*) which will immediately split your data in the same levels as your identifier column. In our example here, as we are looking at both commercial and survey data together, the split factor will contain two levels, one for each data source. See example below:


```R
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# Section 6: Defining the support areas 
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

# To be used later in association with the alpha-parameter, in case a preferential sampling is present.


# 6.1) For single support area
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# 6.1) Defining the support area
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
datatot$split_area <- ifelse(as.character(datatot$Data)=="commercial", "commercial", "survey") #Takes the haul positions of the aggregated time-series 

datatot$split_area <- as.factor(datatot$split_area) #IMPORTANT - needs to be a factor!!
```

The next step is to associate your identifier column to the discretized hauls (within the right row ID order), whose information are stored in the *tmp2* object. Based on your split factor, you then evaluate which hauls are associated to your spatial grid by simply taking the *table* R function as below.

```R
tmpOne <- tmp2; tmpOne$split <- datatot$split_area[tmp2$rowID]
SupportAreaMatrix    <- table(tmpOne$gf, tmpOne$split)

```
We now have created a *SupportAreaMatrix*, which tells you the grid ID that had a haul associated to it (>0) and those who did not (0) - this is done separately for the commercial ans survey data, see:

```R
> head(SupportAreaMatrix)
   
    commercial survey
  1          0      0
  2          0      0
  3          0     11
  4          2     13
  5          0      0
  6          0     10

#This tells you, for example, that your grid ID 3 had no commercial hauls associated to it, whereas the survey data had 11 hauls associated to it. Note that even if no PF is accounted for in the survey data, this column will still appear in your script. 
```


For the *support area*, however, we only need to know those grid ID's that had at least one haul associated to it; hence, we need to identify those rows and assign a TRUE/FALSE statement based on it's nature (TRUE=haul on grid ID; FALSE=no haul associated to any grid ID). See below:

```R
SupportAreaMatrix[]  <- SupportAreaMatrix>0
SupportAreaMatrix    <- ifelse(SupportAreaMatrix==0,FALSE,TRUE)
```

***
**Obs.: If you want define a support area that is not necessarily time-dependent but more space-dependent (e.g., you are aware of specific fishing closure areas), you will need to adapt those few code lines.** 

**The easiest way is to convert those fishing closures, for example, to shapefiles and overlap them to your spatial grid to identify those grid ID's that contains your shapefile.**
***

Here it should be stressed that the above defined support areas are very data driven. Data driven in a sense that for a particular year-quarter only one fishery could represent the data (hence only a small fraction of the study area is defined as the support area), whereas in reality multiple fishery could occur for the same time-period and which would consequently cover a much larger spatial extent to be defined as support area.

One possible way to sidestep this limitation is by creating a buffer zone around the sampling stations that defines the support area; this would increase the overall spatial extent of your support area. Note, nevertheless, that to do so you would need to adapt the code lines to your own taste. Note also that in this case a sensitivity analysis could be done to evaluate the impact of the buffer zones on your support areas and, consequently, on your results.


***
**VERY IMPORTANT** - the haul ID from the *tmp2* object (created in the previous [section](https://github.com/mcr89/LGNB/wiki/model.R-:-section-5) needs to match to the exact same row ID from your *datatot* data frame. By dealing with so many temporary data frames, the corresponded row ID can easily be mixed up which, in turn, can change completely the spatial indexation of your haul. Consequently, this will lead to very unrealistic parameter estimates and spatial predictions.

To avoid such a mistake, the following line needs to be run as a security measure:

```R
# 6.2) Map haulid to data.frame rows 
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# VERY IMPORTANT: haulid must match with the dataframe's row number (in increasing order)
rowid <- match(as.character(tmp2$haulid),as.character(datatot$HLID))
stopifnot(all(is.finite(rowid)))
rowid <- factor(rowid)
```

**The *rowid* object will be later used in the [TMB data section](https://github.com/mcr89/LGNB/wiki/model.R:-section-7), as this security measure was applied all the way to the C++ file; believe it or not, but this can spare you a couple of days working hard in chasing for any potential error in your code lines. 
***

We are now ready to define the TMB data - let's move to the **[next section](https://github.com/mcr89/LGNB/wiki/model.R:-section-7)**