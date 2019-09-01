### Section 6: Defining the support area(s)

This is an important step within the modelling process, as it allows to filter out the spatial prevailed sampling bias that comes with the commercial data. As explained in the **[LGNB paper](www.google.com)**, the definition of a sampling support area (region where a sampling is more likely to occur) is crucial for handling the preferential sampling. 

The easiest (and quickest!) way to define it, is by a visual inspection of the haul positions on a map. In our example below, for example, one can see that the haul positions of the aggregated time series are located more or less consistently throughout the entire Western Baltic Sea. 

***
**Note, however, that this picture changes radically when you start looking at the hauls positions on a more refined time scale as, for example, a quarterly resolution**
***

![SamplingStations](https://user-images.githubusercontent.com/31245558/63971438-b9acc400-caa6-11e9-99b1-02188aeb3c76.png)
![YQSamplingStations](https://user-images.githubusercontent.com/31245558/64026145-79992000-cb3e-11e9-90b7-49216fa809b8.png)

***
From this visual inspection, you can roughly assume that most of the Western Baltic Sea can be assigned as the so-called *support area* - except to some minor areas.

Even though the fishery is highly dynamic in a smaller time-frame (monthly, quarterly, yearly,...), such a dynamic behavior can be automatically accounted for through the support area, as the time-associated preferentially sampled areas lie all within the boundaries of the support area. 



