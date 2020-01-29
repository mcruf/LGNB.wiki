### Section 8: Fitting the LGNB model

You are now ready to fit the LGNB model according to different model structures. This means that you can test models with and without random/fixed effects, and find the model that best describes your ecological process under concern. 


Let's see some examples from the models that were tested in the **[LGNB paper](www.google.com)**:

```R
#~~~~~~~
## M1 ##
#~~~~~~~

# Fixed effects: time-period (only in the observation process)
# Random effects: vessel length (VE_LENcat) & metier(Metiers)
# Offset: log(haul duration)
if (MODEL_FORMULA == "m1") {
  if (INCLUDE %in% c("commercial", "both")) {
    m1 <- buildModelMatrices(fixed = ~ -1 + TimeYear, random = ~ -1 + Metiers,~ -1 + VE_LENcat, offset = quote(log(HaulDur)), data = datatot)
  } else {
    m1 <- buildModelMatrices(fixed = ~ -1 + TimeYear, offset = quote(log(HaulDur)), data = datatot)
  }
  env1 <- fit_model(data, m1, with_static_field = F)
}



#~~~~~~~
## M2 ##
#~~~~~~~

# Fixed effects: time-period and depth (both in the observation process)
# Random effects: vessel length (VE_LENcat) & metier(Metiers)
# Offset: log(haul duration)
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

# Fixed effects: time-period (the observation process) and depth (latent process)
# Random effects: vessel length (VE_LENcat) & metier(Metiers)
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

# Model matrices were now built in such way that it allows to include both fixed and random effects;
# If random effects are included, then a separated formula needs to be specified for each random effect,apart from the fixed effect formula;
# E.g.: buildModelMatrices (~ Fix_A + Fix_B, ~ Random_C -1, ~ Random_D -1);
# In this example, two variables (A and B) are included as fixed effect, and two as random (C and D);

# Note that when a model contains one or more factor covariate (either as fixed or random effect)
# that is data-specific (e.g. metier), one needs to fit the model in such way that it runs with
# the whole formula structure (~ time, ~ metier - 1) for the data in which the factor is present
# (in this case commercial and combined model), and with a subsetted formula structure (~ time)
# for the data in which the factor does not appear (in this case the survey model)

# Note, also, that the buildMoldeMatrices function allows you to specify
# two ways of including the fixed effect of the covariates (if present).
# The first way includes the covariates in the observation process, while the
# second way does it in the latent process. 
# Including covariates in the observation process allows to account for factors that are
# thought to affect the catchability, whereas in the second case it accounts for factors
# that are believed to affect the underlying abundance density field.

***
**Note also that when a model contains one or more factor covariate (either as fixed or random effect)
that is data-specific (e.g. metier), one needs to fit the model in such way that it runs with
the whole formula structure (~ time, ~ metier - 1) for the data in which the factor is present
(in this case commercial and combined model), and with a subsetted formula structure (~ time)
for the data in which the factor does not appear (in this case the survey model). This can be done within a simple *ifelse* statement as shown in the examples above**
***