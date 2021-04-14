### Section 8: Fitting the LGNB model

You are now ready to fit the LGNB model according to different model structures. This means that you can test models with and without random/fixed effects, and find the model that best describes your ecological process under concern. 


The Model matrices were now built in such way that it allows to include both fixed and random effects;
If random effects are included, then a separated formula needs to be specified for each random effect, apart from the fixed effect formula;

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

#### Fixed effect on observation process (i.e., catchability)

# Fixed effects on observation process: time-period (in both data sources), metiers (commercial data), Ship (survey data)
# Fixed effects on latent process: None
# Random effects: vessel ID (whenever commercial data is considered)
# Offset: log(haul duration)


if (MODEL_FORMULA == "m1") {
  if(DATA == "commercial"){
    if(TIME == "YearMonth"){
      
      m1 <- buildModelMatrices(fixed = ~  -1 + YearMonth + metiers, random = ~ -1 + VESSELID, offset = quote(log(HaulDur)), data=datatot)
    } else if(TIME == "YearQuarter"){
      m1 <- buildModelMatrices(fixed = ~  -1 + YearQuarter + metiers, random = ~ -1 + VESSELID, offset = quote(log(HaulDur)), data=datatot)
    } else if(TIME == "Year"){
      m1 <- buildModelMatrices(fixed = ~  -1 + Year + metiers, random = ~ -1 + VESSELID, offset = quote(log(HaulDur)), data=datatot)
    }
    
  } else if(DATA == "survey"){
    if(TIME == "YearMonth"){
      m1 <- buildModelMatrices(fixed = ~ -1 + YearMonth + Ship, offset = quote(log(HaulDur)), data=datatot)
    } else if(TIME == "YearQuarter"){
      m1 <- buildModelMatrices(fixed = ~ -1 + YearQuarter + Ship, offset = quote(log(HaulDur)), data=datatot)
    } else if(TIME == "Year"){
      m1 <- buildModelMatrices(fixed = ~ -1 + Year + Ship, offset = quote(log(HaulDur)), data=datatot)
    }
    
  } else {
    if(TIME == "YearMonth"){
      m1 <- buildModelMatrices(fixed = ~ -1 + YearMonth + Ship + Data + metiers, random = ~ -1 + VESSELID, offset= quote(log(HaulDur)), data=datatot)
    } else if (TIME == "YearQuarter"){
      m1 <- buildModelMatrices(fixed = ~ -1 + YearQuarter + Ship + Data + metiers, random = ~ -1 + VESSELID, offset= quote(log(HaulDur)), data=datatot)
    } else if(TIME == "Year"){
      m1 <- buildModelMatrices(fixed = ~ -1 + Year + Ship + Data + metiers, random = ~ -1 + VESSELID, offset= quote(log(HaulDur)), data=datatot)
    }
  }
  system.time( env1 <- fit_model(data, m1, with_static_field = F, profile=F) )
}



#~~~~~~~
## M2 ##
#~~~~~~~

#### Fixed-effect of depth on catchability

# Fixed effects on observation process: time-period (in both data sources), metiers (commercial data), Ship (survey data), depth
# Fixed effects on latent process: None
# Random effects: vessel ID (whenever commercial data is considered)
# Offset: log(haul duration)
# ( Same as m1, but including an environmental covariate in the observation process. )

if (MODEL_FORMULA == "m2") {
  if(DATA == "commercial"){
    if(TIME == "YearMonth"){
      
      m2 <- buildModelMatrices(~  -1 + YearMonth + metiers + Depth, random = ~ -1 + VESSELID, offset= quote(log(HaulDur)), data=datatot)
    } else if(TIME == "YearQuarter"){
      m2 <- buildModelMatrices(~  -1 + YearQuarter + metiers + Depth, random = ~ -1 + VESSELID, offset= quote(log(HaulDur)), data=datatot)
    } else if(TIME == "Year"){
      m2 <- buildModelMatrices(~  -1 + Year + metiers + Depth, random = ~ -1 + VESSELID, offset= quote(log(HaulDur)), data=datatot)
    }
    
  } else if(DATA == "survey"){
    if(TIME == "YearMonth"){
      m2 <- buildModelMatrices(~ -1 + YearMonth + Ship + Depth, offset = quote(log(HaulDur)), data=datatot)
    } else if(TIME == "YearQuarter"){
      m2 <- buildModelMatrices(~ -1 + YearQuarter + Ship + Depth, offset = quote(log(HaulDur)), data=datatot)
    } else if(TIME == "Year"){
      m2 <- buildModelMatrices(~ -1 + Year + Ship + Depth, offset = quote(log(HaulDur)), data=datatot)
    }
    
  } else {
    if(TIME == "YearMonth"){
      m2 <- buildModelMatrices(~ -1 + YearMonth + Ship + Data + metiers + Depth, random = ~ -1 + VESSELID, offset= quote(log(HaulDur)), data=datatot)
    } else if (TIME == "YearQuarter"){
      m2 <- buildModelMatrices(~ -1 + YearQuarter + Ship + Data + metiers + Depth, random = ~ -1 + VESSELID, offset= quote(log(HaulDur)), data=datatot)
    } else if(TIME == "Year"){
      m2 <- buildModelMatrices(~ -1 + Year + Ship + Data + metiers + Depth, random = ~ -1 + VESSELID, offset= quote(log(HaulDur)), data=datatot)
    }
  }
  system.time( env2 <- fit_model(data, m2, with_static_field = F, profile=F) )
}



#~~~~~~~
## M3 ##
#~~~~~~~

#### Fixed effect of depth on both observation and abundance processes

# Fixed effects on observation process: time-period (in both data sources), metiers (commercial data), Ship (survey data)
# Fixed effects on latent process: Depth
# Random effects: vessel ID (whenever commercial data is considered)
# Offset: log(haul duration)

if (MODEL_FORMULA == "m3") {
  if(DATA == "commercial"){
    if(TIME == "YearMonth"){
      
      m3 <- buildModelMatrices(~  -1 + YearMonth + metiers + Depth, random = ~ -1 + VESSELID, offset = quote(log(HaulDur)), data = datatot)
    } else if(TIME == "YearQuarter"){
      m3 <- buildModelMatrices(~  -1 + YearQuarter + metiers + Depth, random = ~ -1 + VESSELID, offset = quote(log(HaulDur)), data = datatot)
    } else if(TIME == "Year"){
      m3 <- buildModelMatrices(~  -1 + Year + metiers + Depth, random = ~ -1 + VESSELID, offset = quote(log(HaulDur)), data = datatot)
    }
    
  } else if(DATA == "survey"){
    if(TIME == "YearMonth"){
      m3 <- buildModelMatrices(~ -1 + YearMonth + Ship + Depth, offset = quote(log(HaulDur)), data = datatot)
    } else if(TIME == "YearQuarter"){
      m3 <- buildModelMatrices(~ -1 + YearQuarter + Ship + Depth, offset = quote(log(HaulDur)), data = datatot)
    } else if(TIME == "Year"){
      m3 <- buildModelMatrices(~ -1 + Year + Ship + Depth, offset = quote(log(HaulDur)), data = datatot)
    }
    
  } else {
    if(TIME == "YearMonth"){
      m3 <- buildModelMatrices(~ -1 + YearMonth + Ship + Data + metiers + Depth, static = ~ -1 + depth, random = ~ -1 + VESSELID, offset = quote(log(HaulDur)), data = datatot)
    } else if (TIME == "YearQuarter"){
      m3 <- buildModelMatrices(~ -1 + YearQuarter + Ship + Data + metiers + Depth, static = ~ -1 + depth, random = ~ -1 + VESSELID, offset = quote(log(HaulDur)), data = datatot)
    } else if(TIME == "Year"){
      m3 <- buildModelMatrices(~ -1 + Year + Ship + Data + metiers + Depth, static = ~ -1 + depth, random = ~ -1 + VESSELID, offset = quote(log(HaulDur)), data = datatot)
    }
  }
  system.time( env3 <- fit_model(data, m3, with_static_field = F, profile=F) )
}

```

All results are stored in a separate environment **env**, that is specific to the model number.
For instance, if running model "m2", the respective environment will be "env2".

The results extraction and, consequently, the plotting can be done as follows:

```R
# Extract the results
#~~~~~~~~~~~~~~~~~~~~~~


##env1, env2, env3, ....plug-in the number of as many model as you defined above
env1$sdr #get TMB sdreport
env1$s.fixed #get fixed-effect values
env1$s.random




# Plotting
pl <- as.list(env1$sdr, "Estimate") #for the estimated abundances
plsd <- as.list(env1$sdr, "Std. Error") #for the SE of the estimated abundances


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


