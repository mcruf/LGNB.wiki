### Section 6: Defining the support area(s)

This is an important step within the modelling process, as it allows to filter out the spatial prevailed sampling bias that comes with the commercial data. As explained in the **[LGNB paper](www.google.com)**, the definition of a sampling support area (region where a sampling is more likely to occur) is crucial for handling the preferential sampling and is intimately related to the alpha-parameter (tells you the magnitude of the preferential sampling). 

The easiest (and quickest!) way to define the support area, is by a visual inspection of the haul positions on a map. In our example below, for example, one can see that the haul positions of the aggregated time series are located more or less consistently throughout the entire Western Baltic Sea. 

***

![SamplingStations](https://user-images.githubusercontent.com/31245558/63971438-b9acc400-caa6-11e9-99b1-02188aeb3c76.png)

***
**Note, however, that this picture changes radically when you start looking at the hauls positions on a more refined time scale as, for example, a quarterly resolution**
![YQSamplingStations](https://user-images.githubusercontent.com/31245558/64026145-79992000-cb3e-11e9-90b7-49216fa809b8.png)
***

The above visual inspection tells you that most of the Western Baltic Sea can be assigned as the so-called *support area*.

From this pre-defined support area, you can decide whether you want to keep it fixed throughout the whole time-series (meaning one single support area, and thus one single alpha-parameter), or if you want to assign it to the same time resolution you are interested in (meaning one support area for each time-period, and hence multiple alpha-parameters). 

This later option is particularly useful if your fishery is highly dynamic at a smaller time-frame (as the example above, where the fishery change their fishing grounds every quarter of the year).

Let's take a closer look on how this can be done:

***

```R
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# 6) Defining the support areas 
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

# To be used later in association with the alpha-parameter



# 6.1) For single support area
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

# Here the haul positions of the aggregated time-series are taken to assigne
# a unique support area for the whole time-series.
# This is the MSA (model-single-alpha) case for the preferential sampling correction method.

datatot$split_area <- ifelse(as.character(datatot$Data)=="commercial", "commercial", "survey") #Takes the haul positions of the aggregated time-series 

#datatot$split_area <- ifelse(as.character(datatot$Data)=="commercial", YearQuarter, "survey") #Takes the haul positions of the disaggregated time-series to assigne onde support area per time resolution chosen
#(monthly, quarterly, yearly,...). Here a Year-Quarter time resolution is tested. But this method is too much data-driven and therefore no broader conclusions can be dravn from the study.
  

datatot$split_area <- as.factor(datatot$split_area) #IMPORTANT - needs to be a factor!!

kk <- tmp2; kk$split <- datatot$split_area[tmp2$rowID]
SupportAreaMatrix    <- table(kk$gf, kk$split)
SupportAreaMatrix[]  <- SupportAreaMatrix>0
SupportAreaMatrix    <- ifelse(SupportAreaMatrix==0,FALSE,TRUE)
```





