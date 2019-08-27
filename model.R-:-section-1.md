### Section 1: Default inputs
The LGNB model is a flexible framework that allows the user to define a set of different inputs, such as:
* **Stock identity**

* **Type of data (commercial, survey, commercial+survey)**

* **Type of the response variable (needs to be a count data!)**

* **Type of support area (for the preferential sampling nature of the commercial data)**

* **Preferential sampling parameter (alpha) computation**

The script therefore starts by defining inputs and which will be used later as default version when running the model. 
This step is rather a matter of taste as some users prefer to specify those inputs directly along the code.
However, this section is highly recommended if you're going to run several models at the same time and/or run them on the server.  


Hereby more details on this section:




````
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# Section 1: Default inputs
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
STOCK <- c("WBS","KAT")[1] 
````
Here one specifies to which stock the data should be subsetted. In this example, the only option is either the Western Baltic Sea (WBS) or Kattegat (KAT) cod stocks, where WBS stock is set as default. If more stocks are present, one should add them in the vector.


````
INCLUDE  <- c("commercial", "survey", "both") [3] # Vector for data entries 
````
In this step you specify a vector for all your data entries that you want to test in your model. You can apply it either separately for each data source (commercial or survey data) or for both data sources combined (commercial + survey). Here the default configuration was set to the combined dataset, but you can easily switch the number in the bracket to 1 or 2.

***
> **IMPORTANT**: Bear in mind that the names you specify in this vector will need to be consistent throughout the rest of script!
***

``````
RESPONSE <- c("SizeGroup","AgeGroup","Cohort")[2]
``````
Choose whether the model should be applied on a Cohort-basis (when Numbers-at-age is used), or separately for each Size or Age group. If the total number of individuals per Size or Age is used, one can add an additional character in the vector (e.g., Ntot) and adapt the script accordingly. Here the default is set to *AgeGroup*.

``````
ALPHA <- c("No","Single","Multi")[3]
SUPPORT_AREA <- c("One","Several")[2] 

``````
Here it is indicated whether the preferential sampling behaviour should be accounted for and, if so, whether only one or several alpha-parameters should be computed. Combinations include:

@ **ALPHA = "No"** -> Models without alpha parameter (MNA model); can be specified either to models based on one or several support areas.

@ **ALPHA = "Single"** -> Models with a single alpha parameter (MSA model); Used when commercial data are described by only one support area for the entire time series; Can also be applied if the PS should be tested on the survey data;

@ **ALPHA = "Multi"** -> Models with multiple alpha parameters (MMA model); Used when commercial data are described by multiple support areas throughout the time series; Does NOT apply to survey data;

In this case, the correct input combination for each PS correction method is as follows:
* **MNA:** ALPHA="NO" & SUPPORT_AREA="One" 
* **MSA:** ALPHA="Single" & SUPPORT_AREA="One"
* **MMA:** ALPHA="Multi" & SUPPORT_AREA="Several"

``````
# When survey data is used, one can choose either whether the alpha-parameter should be computed or not. 
The default is set to "no", which does not include the alpha parameter in the model structure. 
Switch to "single" if you want to compute the estimated value for the survey data. 
Note that survey data are ALWAYS based on only one support area.

if(INCLUDE == "survey"){
  SUPPORT_AREA <- "One" 
  ALPHA <- c("No","Single")[1] # Default is Multi alphas for commercial; this automatically implies in several support areas
}
``````

Lastly, in **MODEL_CONFIG** you define a default model configuration for a desired response variable (age group, size group, cohort, Ntot,...). This only applies to cases where the user is interested in testing several models, with either different model configurations or response variables (or even both!). 
The **MODEL_CONFIG** is later splitted into **MODEL_FORMULA**, which provides the model number that will be used (e.g., m2, see last section), and into the response-related information **SIZE**, **AGE** or **YEARCLASS**.


``````
if(RESPONSE == "SizeGroup"){
  MODEL_CONFIG <- "m2_S5" #Default model and SizeGroup 5
} else if(RESPONSE == "AgeGroup"){
  MODEL_CONFIG <- "m2_A3" #Default model and AgeGroup 3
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


# For scripting (Useful when running on a HPC)
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
input <- parse(text=Sys.getenv("SCRIPT_INPUT"))
print(input)
eval(input)
stopifnot(INCLUDE %in% c("commercial", "survey", "both"))

``````



> Seems like a lot of information for a start, but you can play a bit around those input values with your own data and see what happens. It is likely that some of those inputs will need to be adapted for your own case study (e.g., if you have more than one stock or only one, if have only survey or commercial data, etc.) 


Now let's go to [Section 2](https://github.com/mcr89/ComSur_model/wiki/model.R-:-section-2)





