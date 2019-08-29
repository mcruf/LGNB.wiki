### **Section 5: Discretize commercial hauls**

When dealing with commercial trawl fisheries, one can immediately perceive that the spatial extension of the sampling unit (trawled distance of the haul) is substantially different from those of the scientific survey data. An example is shown below, where blue and yellow colors relates to the commercial and survey hauls, respectively.

![Trawled_distance](https://user-images.githubusercontent.com/31245558/63944362-ab908080-ca71-11e9-8fee-fc47cf358831.png)

Such a difference should be considered in the modelling procedure, as we do not actually know where the bulk of the catch occurred when dealing with commercial hauls. To do so, we need to discretize the haul along the grid that was created in the previous section and associate it to the respective grid ID.

Here is how you can approach this:

***

We first start by setting up a data frame that contains the information from the haul ID and it's start and end position.
Then, we separately define two matrices, each informing the start and end positions of the haul, respectively.

````R
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# 5) Discretize and associate hauls along grid cells 
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


# 5.1) Setting a data frame containing the haul ID, and start and end long/lat of the haul
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
dat <- data.frame(sampleID=datatot$HLID, start_long=datatot$lonStart,
                  start_lat=datatot$latStart, end_long=datatot$lonEnd, end_lat=datatot$latEnd)

# Plotting trawl paths
#segments(dat$start_long,dat$start_lat, dat$end_long, dat$end_lat, col="red",lwd=1.2)


# 5.2) Define a matrix for the haul´s start and end position
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
mStart <- matrix(c(dat$start_long,dat$start_lat), ncol=2)
mEnd <- matrix(c(dat$end_long,dat$end_lat), ncol=2)



# 5.3) Interpolate points at regular distance (default is 1km)
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
nbpts <- floor(distance(dat$start_long,dat$start_lat, dat$end_long, dat$end_lat) / 1) # one point every 1 km ~ reasonable for a 5x5 km grid
inter_pts <- gcIntermediate(mStart,mEnd, n=nbpts, addStartEnd=FALSE) 
````

The *nbpts* essentially calculates the trawled distance for each individual haul and, given the desired interpolation distance (hereby set to 1km), the function returns how many points can be interpolated in each haul.
The choice on the interpolation distance is very much dependent on your case study, but here, given a 5x5 km spatial grid, we deemed that an interpolation every 1 km would be fine enough.

**Note: the script calls the *distance* function, which is provided from within the *utilities.R* script**

The *nbpts* object is then used within the *gcIntermediate* function and returns a list with the exact spatial position (long/lat) of each interpolated point.

***
The last step of this section consists in linking those interpolated points to the nearest grid vertex, hence assigning it to the closest grid ID.

**Obs.: If you have a large data frame with many hauls, this step can rather time-consuming.**

````R

# 5.4) Associate the discretized hauls to the grid ID 
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# Note that the haul Id MUST be a factor, where each level is the frequency of a particular haul crossing a specific grid ID
tmp <- lapply(1:length(inter_pts), function(i) {
  print(i)
  x <- inter_pts[[i]]
  colnames(x) <- c("lon", "lat") #Needs to be the same names as those in inter_pts
  x <- as.data.frame(x)
  haul.id <- datatot$HLID[i] #Pick the specific haul id
  ind <- gridLocate(gr, x) #Locate the grid ID
  data.frame(haul.id=haul.id, ind=ind, rowID = i) 
})
tmp2 <- do.call("rbind", tmp)
tmp2$haulid <- factor(tmp2$haul.id)
tmp2$gf <- factor(tmp2$ind, 1:nrow(gr))
tmp2 <- tmp2[c("haulid","gf","rowID")] 

````

The returned data frame (tmp2) will be much larger as the original one, as now each row reflects now the amount of interpolated points for each haul with their associated grid ID. See:

````
> head(tmp2,10)
     haulid   gf rowID
1   c*_7673 2013     1
2   c*_7644 1962     2
3   c*_7644 1962     2
4   c*_7644 1962     2
5   c*_7644 1962     2
6   c*_7644 1963     2
7   c*_7644 1963     2
8  c*_12368 1104     3
9  c*_12368 1104     3
10 c*_12368 1104     3
````
If you look for the haul ID *c*_7644* (which corresponds to the second row index), for example, you will see that along it's path, six points were interpolated of which 4 were associated to the grid ID 1962 and two to 1963. You can cross-check this by looking into the second object within the inter_pts list, and ultimately to the nbpts, see:

````
> inter_pts[[2]]
          lon      lat
[1,] 14.85797 55.31636
[2,] 14.87265 55.31542
[3,] 14.88732 55.31448
[4,] 14.90199 55.31354
[5,] 14.91666 55.31259
[6,] 14.93133 55.31165



> nbpts[2]
[1] 6

````
***
**Important:** 

**When survey data are considered, no haul discretization is conducted as they are basically just a single point in space. However, to keep consistency through the whole script, this section should be still run even when only survey data are used. To trick this, back in [section 3](https://github.com/mcr89/LGNB/wiki/model.R-:-section-3) we copy-pasted the haul's long/lat to the lonEnd/latEnd columns.**  
***

Now that we have informed the grid ID to the discretized hauls, it is time to define the support area that will be used to correct for the preferential sampling nature of the commercial data. 

Let's move to the next **[section](https://github.com/mcr89/LGNB/wiki/model.R-:-section-6)**.
