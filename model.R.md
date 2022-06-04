## Familiarize yourself with the R script

Before starting the actual modelling procedure, make sure  you familiarize yourself first with the *model.R* script stored in the **[R folder](https://github.com/mcr89/LGNB/tree/master/R)**! It is very easy to get lost, specially when reaching the last bit of it. 
Hence, to keep track of all the processes in a logical and concise manner, the script was divided into 8 different sections:

* **Default inputs (section 1)**
* **Load data files & packages (section 2)**
* **Binding data files (section 3)**
* **Grid building (section 4)**
* **Discretize commercial hauls (section 5)**
* **Defining the preferential sampling, if present (section 6)**
* **TMB processing (section 7)**
* **Fitting the LGNB model (section 8)** 


The following tutorial is built upon the sources that were used on the paper *[Bridging the gap between commercial fisheries and scientific survey data to model the spatio-temporal dynamics of harvested marine species](https://www.google.com)*. Yet, due to sensitivity information contained in the commercial fisheries data, only a random subset of the original data (5%) were disposed for the tutorial, with sensitive information removed and information on catch re-arranged. This mimicks, to some extent, the original data and can be used in the present tutorial.

***
Note: this script assumes that your entry data are already cleaned; so conventional data cleaning & handling procedures were omitted from the present tutorial. 
*** 

Let´s move to the **[first section](https://github.com/mcr89/LGNB/wiki/model.R-:-section-1)**



