### Section 8: Fitting the LGNB model

You are now ready to fit the LGNB model according to different model structures. This means that you can test models with and without random/fixed effects, and find the model that best describes your ecological process under concern. 


The Model matrices were now built in such way that it allows to include both fixed and random effects;
If random effects are included, then a separated formula needs to be specified for each random effect,apart from the fixed effect formula;

E.g.: buildModelMatrices (~ Fix_A + Fix_B, ~ Random_C -1, ~ Random_D -1);
In this example, two variables (A and B) are included as fixed effect, and two as random (C and D);


The buildMoldeMatrices function allows you to specify two ways of including the fixed effect of the covariates (if present), namely:
* **covariate in the observation process**
* **covariate in the latent process**

While the first case allows to account for factors that are thought to affect the catchability, 
the second case accounts for factors that are believed to affect the underlying abundance density field.


***
**Note that when a model contains one or more factor covariate (either as fixed or random effect)
that is data-specific (e.g. metier), one needs to fit the model in such way that it runs with
the whole formula structure (~ time, ~ metier - 1) for the data in which the factor is present
(in this case commercial and combined model), and with a subsetted formula structure (~ time)
for the data in which the factor does not appear (in this case the survey model). This can be done within a simple *ifelse* statement as shown in the examples below**
***



Let's see some examples:

```R
#~~~~~~~
## M1 ##
#~~~~~~~

# Fixed effect on catchability
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# Fixed effects on observation process: time-period (in both data sources), metiers (commercial data), Ship (survey data)
# Fixed effects on latent process: None
# Random effects: vessel ID (whenever commercial data is considered)
# Offset: log(haul duration)

if (MODEL_FORMULA == "m1") {
  if(DATA == "commercial"){
    m1 <- buildModelMatrices(~  -1 + YearQuarter + metiers,~ random = -1 + VESSELID, offset= quote(log(HaulDur)), data=datatot)
  } else if(DATA == "survey"){
    m1 <- buildModelMatrices(~ -1 + YearQuarter + Ship, offset = quote(log(HaulDur)), data=datatot)
  } else {
    m1 <- buildModelMatrices(~ -1 + YearQuarter + Ship + Data + metiers, random = ~ -1 + VESSELID, offset= quote(log(HaulDur)), data=datatot)
  }
  system.time( env1 <- fit_model(data, m1, with_static_field = F, profile=F) )
}



#~~~~~~~
## M2 ##
#~~~~~~~

# Fixed-effect of depth on catchability
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

# Same as m1, but including an environmental covariate in the observation process.

if (MODEL_FORMULA == "m2") {
  if (INCLUDE %in% c("commercial", "both")) {
    m2 <- buildModelMatrices(fixed = ~ -1 + TimeYear + Depth, random = ~ -1 + Metiers, ~ -1 + VE_LENcat, offset = quote(log(HaulDur)),  data = datatot)
  } else {
    m2 <- buildModelMatrices(fixed = ~ -1 + TimeYear + Depth, offset = quote(log(HaulDur)), data=datatot)
  }
  env2 <- fit_model(data, m2, with_static_field = F)
}




#~~~~~~~
## M3 ##
#~~~~~~~

# Fixed effect on catchability and latent field
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

# Fixed effects on observation process: time-period (in both data sources), metiers (commercial data), Ship (survey data), and depth 
# Fixed effects on latent process: Depth
# Random effects: vessel ID (whenever commercial data is considered)
# Offset: log(haul duration)

if (MODEL_FORMULA == "m3") {
  if (INCLUDE %in% c("commercial", "both")) {
    m3 <- buildModelMatrices(fixed = ~ -1 + TimeYear, random = ~ -1 + Metiers, ~ -1 + VE_LENcat, static = ~ -1 + depth ,offset = quote(log(HaulDur)), data = datatot)
  } else {
    m3 <- buildModelMatrices(fixed = ~ -1 + TimeYear, static = ~ -1 + depth ,offset = quote(log(HaulDur)), data=datatot)
  }
  env3 <- fit_model(data, m3, with_static_field = F)
}

```

All results are stored in a separate environment **env**, that is specific to the model number.
For instance, if running model "m2", the respective environment will be "env2".

The results extraction and, consequently, the plotting can be done as follows:

```R
# Extract the results
#~~~~~~~~~~~~~~~~~~~~~~


env2$sdr #get TMB sdreport
env2$s.fxied #get fixed-effect values
env2$s.random

# Replace env2 by the appropriate model ID that was run


# Plotting
pl <- as.list(env2$sdr, "Estimate") #for the estimated abundances
plsd <- as.list(env2$sdr, "Std. Error") #for the SE of the estimated abundances


nr <- nlevels(factor(datatot$Year))
nc <- 4

par(mfrow=c(nr,nc))


# Plot estimated abundance fields
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
for(i in 1:ncol(pl$eta_density)){
image(gr, concTransform(pl$eta_density[,i]),col=tim.colors(99))
  title(levels(datatot$YearQuarter)[i])
}


# For the SE of the estimated abundance field
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
for(i in 1:ncol(pl$eta_density)){
  image(gr, concTransform(plsd$eta_density[,i]),col=tim.colors(99))
  title(levels(datatot$YearQuarter)[i])
}


```


