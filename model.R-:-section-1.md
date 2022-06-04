### Section 1: Default inputs
The LGNB model is a flexible framework that allows the user to define a set of different inputs, such as the:
* **Stock identity**

* **Type of data (commercial, survey, commercial+survey)**

* **Type of the response variable (as long as count data is considered!)**

* **Sampling nature (randomized (e.g., survey) or targeted (preferential sampling of e.g, commercial data))**

* **Temporal resolution to which the model will be ran**


The script therefore starts by defining these inputs, which will be used later as a default version when running the model. This step is rather a matter of taste as some users prefer to specify those inputs directly along the code.
However, this section is highly recommended if you are going to run several models at the same time and/or run them on a HPC.  

***



````R
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# Section 1: Default inputs
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
STOCK <- c("WBS","KAT")[1] 
````
Here you can specify to which stock the data should be subsetted. In this example, the only option is either the Western Baltic Sea (WBS) or Kattegat (KAT) cod stocks, where WBS stock is set as default. 

If more stocks are present, you need to add them in the vector and adjust the script accordingly!


````R
DATA  <- c("commercial", "survey", "both") [3] # Vector for data entries 
````
In this step you specify a vector for all your data entries that you want to test in your model. You can apply it either separately for each data source (commercial or survey data) or for both data sources combined (integrated model; commercial + survey). The default configuration was set to the integrated data, but you can easily switch the number in the bracket to 1 or 2.

***
> **IMPORTANT**: Bear in mind that the names you specify in this vector will need to be consistent throughout the rest of the script!
***

``````R
RESPONSE <- c("SizeGroup","AgeGroup","Cohort")[2]
``````
Choose whether the model should be applied on a Cohort-basis (when Numbers-at-age is used), or separately for each Size or Age group. If the total number of individuals per Size or Age is used, you can add an additional character in the vector (e.g., Ntot) and adapt the script accordingly. Here the default is set to *AgeGroup*.

``````R
PS <- c("No","One","Two")[1] #Define how the sampling nature should be accounted for
``````
Here it is indicated whether the preferential sampling behaviour (PS) should be accounted for. The default is set to ''no PF''.

@ **PS = "No"** -> No preferential sampling is accounted for; hence, no alpha parameter is computed

@ **PS = "One"** -> Preferential sampling is accounted only for the **commercial data.**

@ **PS = "Two"** -> Preferential sampling is accounted in both survey and commercial data; applies only to the integrated model (DATA="both"); hence, one alpha parameter is computed for each data source

We normally assume that the survey data does not suffer from a preferential sampling. Thus, when indication only "One" PS in the list above, it will not compute the PS if the survey data is considered. However, it might be of interest to attest its non preferential sampling nature when dealing with the integrated data. Thus, in the PS specification above, we included an extra item (PS = Two), which computes an alpha-parameter (PS) for each individual data source. Note that the latter only applies to the integrated model.

Now let's choose the temporal resolution to which the model will be applied. One can choose between a monthly (YearMonth), quarterly (YearQuarter) or yearly (Year) resolution. If the user desires a coarser or even finer resolution, include here an extra argument in the vector below and update the script wherever necessary.
````R
TIME <- c("YearMonth","YearQuarter","Year")[2] #Define the temporal resolution; default is set on a quarterly basis.
````


Lastly, in **MODEL_CONFIG** you define a default model configuration for a desired response variable (age group, size group, cohort, Ntot,...). This only applies to cases where the user is interested in testing several models, with either different model configurations or response variables (or even both!). 
The **MODEL_CONFIG** is later splitted into **MODEL_FORMULA**, which provides the model number that will be used (e.g., m2, see last section), and into the response-related information **SIZE**, **AGE** or **YEARCLASS**.


``````R
if(RESPONSE == "SizeGroup"){
  MODEL_CONFIG <- "m1_S5" #Default model and SizeGroup 5
}else if(RESPONSE == "AgeGroup"){
  MODEL_CONFIG <- "m1_A3" #Default model and AgeGroup 3
} else if(RESPONSE == "Cohort")
  MODEL_CONFIG <- "m1_2005" #Default model when applied on cohort-basis (2005 cohort) 


MODEL_CONFIG <- strsplit(MODEL_CONFIG, "_")[[1]]
MODEL_FORMULA <- MODEL_CONFIG[1]

if(RESPONSE == "SizeGroup"){
  SIZE <- MODEL_CONFIG[2]
} else if(RESPONSE == "AgeGroup"){
  AGE <- MODEL_CONFIG[2]
} else if(RESPONSE == "Cohort")
  YEARCLASS <- MODEL_CONFIG[2]
``````



> Seems like a lot of information for a start, but you can play a bit around those input values to see what happens. It is likely that some of those inputs will need to be adapted for your own case study (e.g., if you only have one stock, or if you are using only one data source, etc.). So please keep that in mind and tailor the script to your needs.


Now let's go to [Section 2](https://github.com/mcr89/LGNB/wiki/model.R-:-section-2)





