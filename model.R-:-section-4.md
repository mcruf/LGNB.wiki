### Section 4: Building the spatial grid

As we are dealing with spatio-temporal models, setting-up a spatial grid is of utmost importance to estimate and predict abundances across the considered study area and time frame. 

For computational reasons, the grid approximates the continuous spatial field through its discretization into smaller units (the so-called grid cells). The smaller the spatial unit (i.e., higher spatial resolution of the grid), the more computationally intensive will be the final calculations.

Hence, the grid size is very much dependent on your research objectives, and extra care should be devoted when building the grid. 


Make sure to install the *gridConstruct* package, in case you have not done this already back in section 2. 

````R
devtools::install_github("kaskr/gridConstruct",subdir="gridConstruct") # To install the gridConstruct package
````

***
Before building the grid, you need to define a temporary data frame with the mean geolocations of each sampling station.
Here it is **VERY IMPORTANT** to keep the same spatial grid for both data sets (even when using only one). To do so, we recommend taking one data type (e.g., commercial) as a reference. See from our case study below:
 



````R

#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# Section 4: Building grid for the study area
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

# 4.1) Creating a data frame with mean values of long and lat
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
comFULL$lon_mean <- rowMeans(comFULL[,c("lonStart", "lonEnd")])
comFULL$lat_mean <- rowMeans(comFULL[,c("latStart", "latEnd")])

df <- data.frame(lon=comFULL$lon_mean, lat=comFULL$lat_mean) #temporary df

````

Note that in our case study we used the complete commercial dataset (*comFULL*; recap from [Section 2](https://github.com/mcr89/LGNB/wiki/model.R-:-section-2)), as it contained the highest amount of data, and therefore refining more the grid.

From the temporary data frame, it then follows:

````R

# 4.2) Building the grid
#~~~~~~~~~~~~~~~~~~~~~~~~~
grid <- gridConstruct2(df,km=20,scale=1.2)
gr <- gridFilter2(grid,df,icesSquare = T,connected=T)
# plot(gr)

````

**Note that for the example here, we choose a very coarse grid (30 x 30 km). This will speed-up considerably the time to run the model. But when applying to your data, a more refined grid is highly recommended.**

To build the grid you could directly call the *gridConstruct* function from the gridConstruct R-package. 
Nevertheless, in the example above the function was adapted (*gridConstruct2*) in order to include a more detailed
shapefile of the study area, and thus refine even more the grid. 

It is therefore up to you which function to chose; Note, however, that if you use the the adapted gridConstruct function from above, you will need to update the function in the -*[utilities.R](https://github.com/mcr89/LGNB/tree/master/R)* script to accommodate your own shapefile for your study area.  

***
For more details on the gridConstruct's function arguments, refer to https://github.com/kaskr/gridConstruct/blob/master/gridConstruct/R/grid.R  
***

When running the girdConstruct/gridConstruct2 function, you will see that the spatial extension of the grid
will likely go much beyond the study area (as in the example above). This can sometimes slower the model running time and since some of the areas are not needed at all, you can opt to filter out those areas.

To do this, the *gridFilter* function from the gridConstruct R-package can be used. In the example herein, we call the 
*gridFilter2* function as, once more, minor adaptations on the original function was done in order to improve the grid filtering. 


***
Here you can compare the standard and filtered grid

![spatialGrid](https://user-images.githubusercontent.com/31245558/63942535-3bccc680-ca6e-11e9-829d-f67f4c49f835.png)

**Note that the grid above is based on a 5x5 Km grid.**
***

**Obs.: Bear in mind that the gridFilter function takes only the ICES rectangle as reference; hence, if your study area is outside Europe you will likely need to fully adapt this function to your own case study** 


Let's go to **[Section 5](https://github.com/mcr89/LGNB/wiki/model.R-:-section-5)**.
