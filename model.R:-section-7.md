### Section 7: TMB processing

As soon as you went through all the data pre-processing from the previous sections, you can finally start to set-up the data and parameters entries that are necessary to optimize and minimize the LGNB model within TMB.

But before actually starting with the TMB data/parameter processing, you will first need to translate your spatial grid into a sparse matrix - this is of **utmost** importance for the spatial correlation computation. 

Also, as the LGNB model is entirely built within a C++ file, you will need to compile and load it within your R environment. 

You can do this fairly quick, as shown below:


````R
#~~~~~~~~~~~~~~~~~~~~~~~~~~~
# Section 7: TMB processing
#~~~~~~~~~~~~~~~~~~~~~~~~~~~

# 7.1) Sparse matrices for GMRF: Q = Q0+delta*I
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Q0 <- -attr(gr,"pattern")
diag(Q0) <- 0
diag(Q0) <- -rowSums(Q0)
I <- .symDiagonal(nrow(Q0))



# 7.2) Compile LGNB model
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~
if(.Platform$OS.type == "windows") setwd("C:/Users/mruf/Documents/LGNB/src") #Set your own directory where the C++ is stored
compile("model.cpp")
dyn.load(dynlib("model"))
````

***

The next step is to "prepare" the TMB data; this means that you need to link the information from your R script to the set of data and parameters entries that describe the LGNB model.

To link the data, you will basically need to associate the following basic elements:
- Time-frame you want to use for the temporal correlation (AR-1 process);
- Spatial grid for the spatial correlation;
- Sparse and identity matrices derived from the spatial grid (also for spatial correlation);
- Estimation and prediction matrix (to include covariates, offsets, etc.);
- Row ID (to avoid mismatch between row index to its correspondent haul index; **[see section 6](https://github.com/mcr89/LGNB/wiki/model.R-:-section-6)** 
- Response variable;
- Support area matrix (for the preferential sampling);
- Data indicator;


Here is how you can do this:

```R
# 7.3) Prepare TMB data
#~~~~~~~~~~~~~~~~~~~~~~~~~~~
# TMB data are set in such way that it automatically
# recognizes the data-specific inputs. 



# 7.3.1) Linking R data to TMB data
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
data <- list(
  time = datatot$YearQuarter[rowid],
  gf = tmp2$gf  ,              
  rowid = rowid  ,
  response = datatot$Response,
  Q0 = Q0,
  I = I,
  Xpredict = matrix(0,0,0),
  Apredict = factor(numeric(0)),
  SupportAreaMatrix = SupportAreaMatrix,
  SupportAreaGroup = if(SUPPORT_AREA == "Several"){
    as.factor(datatot$split_area2)
  } else if(SUPPORT_AREA == "One"){
    as.factor(datatot$split_area)
  },
  Data=datatot$Data,
  h = mean(summary(as.polygons(gr))$side.length) #To be used later to plot the spatial decorrelation as a function of distance
)
``` 

***
**Note that here we include a *SupportAreaGroup*, which tells the LGNB model how many support areas will be used for the modelling.**
***

We now need to link the parameters defined in the LGNB C++ file to R, in order to optimize and minimize the objective function (i.e., the mathematical function that describes the LGNB model).

Linking the parameters involves defining their initial values, which in most of the cases is based upon prior knowledge. For example, as a *priori* we do not expect any preferential sampling, we can set the initial values for the alpha-parameter to zero. Similarly, for the temporal correlation parameter we can set its initial value to 2, as previous modelling experiences have estimated values close to 2. See:

```R
  parameters <- list(
    eta_density = matrix(0,nrow(Q0),length(time_levels)),
    eta_nugget = numeric(0),
    logdelta = -4,       # Check values
    logscale = 0,        # Check values
    logsd_nugget = 0,    # Check values
    time_corr = 2,       # Check values
    beta = rep(0, ncol(data$X)),
    logphi = rep(0, length(data$response)>0 ),
    alpha = rep(0, nlevels(data$SupportAreaGroup))
  )
```

You should not need to change the values defined herein; nevertheless, it could happen that for your specific case study the model could not converge (or leads to non-realistic parameter estimates). This, in turn, could indicate (but not necessarily!) that the initial parameter values are not suited for your case study, and therefore you would need to change their initial values and see how sensitive the model results are to those changes.

This parameter-linkage is done from within the *fit_model* function, that was specifically developed for the LGNB model.
Besides specifying the parameter's initial values, it also creates the model object (through the MakeADFun function) and it's respective minimization (through the nlminb function). 

This is how the *fit_model* function looks like:

```R
# 7.3.2) Optimize and minimize the objective function
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

fit_model <- function(data, model_struct=NULL, with_static_field=FALSE) {
  time_levels <- levels(data$time) # There must be at least one time levels; They MUST match between the two data types!
  grid_nlevels <- nlevels(data$gf)
  data$doPredict <- 0
  data$offset <- model_struct$offset 
  
  if(FALSE) { ## FIXME: prediction disabled
    ## Stuff for prediction: Dummy dataset that matches the space time grid:
    ## Xpredict: design matrix for prediction
    ## Apredict: Area factor for prediction
    ##DFpredict <- expand.grid(gf=levels(data$gf), time=levels(data$time))
    DFpredict <- expand.grid(gf=levels(data$gf), time=levels(data$time))
    ## FIXME: We should include depth and covariates here !
    ##        But that requires depth on the entire grid...
    Xpredict <- model.matrix(~time, data=DFpredict) ## <-- gear removed
    stopifnot( all( colnames(Xpredict) %in% colnames(data$X) ) ) ## Validity check
    tmp <- matrix(0, nrow(Xpredict), ncol(data$X))
    tmp[,match(colnames(Xpredict), colnames(data$X))] <- Xpredict
    data$Xpredict <- tmp
    data$Apredict <- factor(icesSquare(gr))
  }
  ## Perhaps we want measure all indices relative to a fixed reference square:
  ##   plot(cod, plot.response = FALSE)
  ## "42G1" seems appropriate
  ## data$refindex <- which(levels(data$Apredict) == "42G1")
  data$refindex <- 0 ## <-- Disable
  
  parameters <- list(
    eta_density = matrix(0,nrow(Q0),length(time_levels)),
    eta_nugget = numeric(0),
    logdelta = -4,       # Check values
    logscale = 0,         # Check values
    logsd_nugget = 0,    # Check values
    time_corr = 2,       # Check values
    beta = rep(0, ncol(data$X)),
    logphi = rep(0, nlevels(data$Data) ),
    alpha = rep(0, nlevels(data$SupportAreaGroup))
  )
  parameters$eta_static <- rep(0, grid_nlevels * with_static_field )
  parameters$logdelta_static <- rep(0, 1 * with_static_field )
  parameters$logscale_static <- rep(0, 1 * with_static_field )
  
  ## Plugin model specification
  if(!is.null(model_struct)) {
    data$Xs                 <- model_struct$Xs
    data$X                  <- model_struct$Xf
    data$beta_r_fac         <- model_struct$beta_r_fac
    parameters$beta         <- model_struct$beta
    parameters$beta_r       <- model_struct$beta_r
    parameters$beta_s       <- model_struct$beta_s
    parameters$beta_r_logsd <- model_struct$beta_r_logsd
    data$which_beta_time    <- guess_time_effects_in_beta(data, time_levels)
  }
  
  ## Prior std dev on fixed effects (for robustness only)
  data$huge_sd <- 100
  
  map <- list()
  if(TRUE) map$logsd_nugget <- factor(NA)
  
  if(ALPHA == "No" & INCLUDE == "both"){
    map$alpha <- factor(rep(NA,nlevels(data$SupportAreaGroup)))
  } else if(ALPHA == "No" & INCLUDE == "commercial") {
    map$alpha <- factor(rep(NA,nlevels(data$SupportAreaGroup)))
  } else if(ALPHA == "No" & INCLUDE == "survey"){
    map$alpha <- factor(rep(NA,nlevels(data$SupportAreaGroup)))
  } else if(ALPHA == "Single I"){
    # map$alpha = factor(map$alpha)
  } else if(ALPHA == "Single II"){
    map$alpha <- factor(levels(data$SupportAreaGroup) != "survey") 
    map$alpha = factor(map$alpha)
  } else if(ALPHA == "Multi"){
    # map$alpha = factor(map$alpha)
  } 
  
  
  if(length(parameters$beta)>0 || length(parameters$beta)>0) {
    profile <- c("beta")
  } else {
    profile <- NULL
  }
  
  obj <- MakeADFun(data, parameters, random=c("eta_density","eta_nugget","eta_static","beta_r"),
                   profile = profile,
                   map=map, DLL="model")
  
  obj$env$tracepar <-TRUE
  
  .GlobalEnv$obj <- obj ## Copy for debugging
  runSymbolicAnalysis(obj)
  fit <- nlminb(obj$par,obj$fn,obj$gr)
  if(FALSE) { ## FIXME: disabled
    rep <- obj$report(obj$env$last.par.best)
    rownames(rep$logindex) <- levels(data$Apredict)
    colnames(rep$logindex) <- levels(data$time)
  }
  
  sdr <- sdreport(obj)
  s <- summary(sdr)
  est <- s[rownames(s) != "eta_density" & rownames(s) != "eta_nugget",]
  s <- summary(sdr,p.value = TRUE)
  s1 <- s[rownames(s) == "beta",]
  rownames(s1) <- head(colnames(data$X), nrow(s1)) # extracting names of the fixed effects
  s.fixed <- s1
  s1 <- s[rownames(s) == "beta_r",]
  rownames(s1) <- tail(colnames(data$X), nrow(s1)) # extracting names of random effects
  s.random <- s1
  
  s1
  s2 <- s[rownames(s) == "eta_density",]
  return(environment())
}

```

**This function looks indeed intimidating, but for your convenience, you do not need to modify anything on it (except, the initial values for the parameters, if extremely necessary)!**



***
If you are interested in predicting the specie's abundance in relation to
a set of environmental covariates, you need to make sure that you extract the values of the covariate for each
single node of your grid.

To do so, refer to the *Extract_Covariates_Predictions.R* script, at BLABLAA

Having done this, you just need to run the lines below

```R
# 7.3.3) Include environmental covariates for prediction
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

covariates <- readRDS("C:/Users/mruf/Documents/LGNB/Data/pred_covariates.rds")

attr(datatot, "static") <- covariates

```

***




Now we are almost ready to fit our LGNB model, but one minor thing reminds, namely: building the model matrix.

Whenever you are running a model (e.g., GLM within R basic functions), all your information is stored in matrices. So if you, for example, specify a model as **response ~ intercept + covariate A + covariate B**, these information will be stored in a so-called *design matrix*, where you would have typically two vectors (one for the response, another for the intercept) and one covariate matrix. 

To do so, you could usually rely on the *model.matrix* R basic function. However, this function provides some serious limitation when some factor levels of a particular covariate present NAs. The function normally removes empty factor levels, but when dealing with both datasets together (combined model), keeping all factor levels is very important to fit the model.

For instance, the métier effect is only present in the commercial data. Thus, when binding both datasets, the final dataframe (herein called as *datatot*) will have empty factor levels for the survey data whenever the métier column is regarded.

```
> datatot[1640:1655,c("Data","Metiers")]
           Data             Metiers
2287 commercial OTB_DEF_>=105_1_120
2288 commercial  OTB_DEF_90-104_0_0
2290 commercial OTB_DEF_>=105_1_120
2291 commercial OTB_DEF_>=105_1_120
2292 commercial OTB_DEF_>=105_1_120
2293 commercial OTB_DEF_>=105_1_120
2297 commercial  OTB_DEF_90-104_0_0
1809     survey                <NA>
2100     survey                <NA>
3100     survey                <NA>
4100     survey                <NA>
5100     survey                <NA>
6100     survey                <NA>
7100     survey                <NA>
8100     survey                <NA>
9100     survey                <NA>
```

Thus, to circumvent this problem, we modified the *model.matrix* R function within our own created function (buildModelMatrices). The function provides a user-friendly interface, where you can specify your model in a similar way as done within a GLM(M)/GAM(M) formulation. The nice aspect of this function is that the fixed effect(s), random effect(s) and offset(s) can be defined as a standard model formula (see **[section 8](https://github.com/mcr89/LGNB/wiki/model.R:-section-8)** for more details).

Here it should be noted that the function also ensures that the model matrix recognizes immediately which data type is used as an input (commercial, survey or commercial+survey), and thereby adapting itself according to the data considered. 

```R
# 7.4) Model matrix
#~~~~~~~~~~~~~~~~~~~
buildModelMatrices <- function(fixed, random=NULL, ..., offset=NULL, static=NULL, data) {
  mm <- function(formula, data) {
    ##myna<-function(object,...){object[is.na(object)]<-0; object}
    mf <- model.frame(formula, data, na.action=na.pass)
    ans <- model.matrix(formula, mf)
    ans[is.na(ans)] <- 0
    ans
  }
  Xf <- mm(fixed, data=data)
  if(!is.null(random))
    Xr <- lapply(list(random, ...), mm, data=data)
  else
    Xr <- list(matrix(NA, nrow(Xf), 0))
  if(!is.null(static))
    Xs <- mm(static, data=attr(data,"static"))
  else
    #Xs <- matrix(NA, 0, 0) # Kasper's version; works on my local machine but not in hpc
    Xs <- matrix(NA, nrow(gr), 0) #works on both local machine and hpc
  nr <- sapply(Xr, ncol)
  nf <- ncol(Xf)
  beta <- rep(0, nf)
  beta_r <- rep(0, sum(nr))
  beta_r_fac <- factor(rep(1:length(nr), nr))
  beta_r_logsd <- rep(0, nlevels(beta_r_fac))
  offset <- eval(offset, data)
  ns <- ncol(Xs)
  beta_s <- rep(0, ns)
  if(!is.null(offset)) stopifnot(is.numeric(offset)) else offset <- numeric(0)
  list(Xf=cbind(Xf, do.call("cbind", Xr)), Xs=Xs, nr=nr, nf=nf, ns=ns, beta=beta, beta_s=beta_s, beta_r=beta_r, beta_r_fac=beta_r_fac, beta_r_logsd=beta_r_logsd, offset=offset)
}

```
***

You have now completed all modelling pre-processing - this means, thus, that you can finally get your hands on fitting your model :)

Let's move to the very **[last section](https://github.com/mcr89/LGNB/wiki/model.R:-section-8)** of the LGNB model R-script.

