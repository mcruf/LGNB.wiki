### **Section 5: Discretize commercial hauls**

When dealing with commercial trawl fisheries, one can immediately perceive that the spatial extension of the sampling unit (trawled distance of the haul) is substantially different from those of the scientific survey data.

An example is shown below, where blue and yellow colors relates to the commercial and survey hauls, respectively.

***
![Trawled_distance](https://user-images.githubusercontent.com/31245558/63944362-ab908080-ca71-11e9-8fee-fc47cf358831.png)
***
Such difference should be naturally considered during the modelling process, as we do not actually know where the bulk of the catch occurred when dealing with commercial hauls. To do so, we need to discretize the haul along the grid that was created in the previous section and associate it to the respective grid ID.


To do so, we first start by setting up a data frame that contains the information from the haul ID and it's start and end position. Then, we separately define two matrices, each informing the start and end positions of the haul, respectively.

````R
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# Section 5: Discretize and associate hauls along grid cells 
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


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
nbpts <- floor(distance(dat$start_long,dat$start_lat, dat$end_long, dat$end_lat) / 1) # one point every 1 km
inter_pts <- gcIntermediate(mStart,mEnd, n=nbpts, addStartEnd=FALSE) 
````

The *nbpts* essentially calculates the trawled distance for each individual haul and, given the desired interpolation distance (hereby set to 1km), the function returns how many points can be interpolated in each haul.
The choice on the interpolation distance is very much dependent on your case study, but here, given a 15x15 km spatial grid, we deemed that an interpolation every 1 km would be fine enough.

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

The returned data frame (tmp2) will be much larger as the original one, as now each row reflects the amount of interpolated points for each haul with their associated grid ID. See:

````
> head(tmp2,30)
   haulid  gf rowID
1    c*_1 110     1
2    c*_1 110     1
3    c*_1 110     1
4    c*_1 110     1
5    c*_1 110     1
6    c*_1 110     1
7    c*_1 110     1
8    c*_1 110     1
9    c*_1 110     1
10   c*_1 110     1
11   c*_1 110     1
12   c*_1 110     1
13   c*_1 110     1
14   c*_1 110     1
15   c*_4 134     2
16   c*_4 134     2
17   c*_4 134     2
18   c*_4 134     2
19   c*_4 134     2
20   c*_4 134     2
21   c*_4 134     2
22   c*_4 134     2
23   c*_4 134     2
24   c*_4 134     2
25   c*_4 134     2
26   c*_4 135     2
27   c*_4 135     2
28   c*_5 112     3
29   c*_5 112     3
30   c*_5 112     3
````
If you look for the haul ID *c*_4* (which corresponds to the second row index; see datatot[2,]), for example, you will see that along it's path, thirteen points were interpolated which are associated to the grid ID 134 and 135 (gf column). You can cross-check this by looking into the second object within the inter_pts list, and ultimately to the nbpts, see:

````
> inter_pts[2]
[[1]]
           lon      lat
 [1,] 10.73863 55.61757
 [2,] 10.75220 55.61340
 [3,] 10.76577 55.60923
 [4,] 10.77934 55.60506
 [5,] 10.79290 55.60089
 [6,] 10.80646 55.59672
 [7,] 10.82002 55.59254
 [8,] 10.83358 55.58837
 [9,] 10.84713 55.58419
[10,] 10.86068 55.58001
[11,] 10.87423 55.57583
[12,] 10.88777 55.57165
[13,] 10.90131 55.56747


> nbpts[2]
[1] 13

````
***
**Important:** 

**When survey data are considered, no haul discretization is conducted as they are basically just a single point in space. However, to keep consistency through the whole script, this section should be still run even when only survey data are used. To trick this, back in [section 3](https://github.com/mcr89/LGNB/wiki/model.R-:-section-3) we copy-pasted the haul's long/lat to the lonEnd/latEnd columns.**  
***

Now that we have informed the grid ID to the discretized hauls, it is time to define the support area that will be used to correct for the preferential sampling nature of the commercial data. 

Let's move to the next **[section](https://github.com/mcr89/LGNB/wiki/model.R-:-section-6)**.
