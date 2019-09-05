### Section 8: Fitting the LGNB model

You are now ready to fit the LGNB model according to different model structures. This means that you can test models with and without random/fixed effects, and find the model that best describes your ecological process under concern. 


Let's see some examples from the models that were tested in the **[LGNB paper](www.google.com)**:

```R
## M1: Fixed effects: time-period; Random effects: vessel length & metier 
if (MODEL_FORMULA == "m2") {
  if (INCLUDE %in% c("commercial", "both")) {
    m1 <- buildModelMatrices(~ timeyear2 + offset(log(HaulDur)), ~metiers-1 + VE_LENcat-1, data=datatot)
  } else {
    m1 <- buildModelMatrices(~ timeyear2 + offset(log(HaulDur)), data=datatot)
  }
  env1 <- fit_model(data, m1, with_static_field = F)
}


## M2: Fixed effects: time-period and sea bottom Depth; Random effects: vessel length & metier
if (MODEL_FORMULA == "m3") {
  if (INCLUDE %in% c("commercial", "both")) {
    m2 <- buildModelMatrices(~ timeyear2 + Depth + offset(log(HaulDur)), ~metiers-1 + VE_LENcat-1, data=datatot)
  } else {
    m2 <- buildModelMatrices(~ timeyear2 + Depth + offset(log(HaulDur)), data=datatot)
  }
  env2 <- fit_model(data, m2, with_static_field = F)
}


## M3: Fixed effects: time-period & Depth^2; Random effects: vessel length & metier
if (MODEL_FORMULA == "m4") {
  if (INCLUDE %in% c("commercial", "both")) {
    m3 <- buildModelMatrices(~ timeyear2 + poly(Depth,2) + offset(log(HaulDur)), ~metiers-1 + VE_LENcat-1, data=datatot)
  } else {
    m3 <- buildModelMatrices(~ timeyear2 + poly(Depth,2) + offset(log(HaulDur)), data=datatot)
  }
  env3 <- fit_model(data, m3, with_static_field = F)
}
```

Note that here we rely on both *buildModelMatrices* and *fit_model* functions created in the previous section. 
The model matrices were now built in such way that it allows to include both fixed and random effects.
If random effects are included, then a separated formula needs to be specified, apart from the fixed effect formula, as the example below

*buildModelMatrices (~ Fix_1 + Fix_2, ~ Random_1 -1)*

Here, for example, two variables are included as fixed effect and one as random effect.

***
**Note also that when a model contains one or more factor covariate (either as fixed or random effect)
that is data-specific (e.g. metier), one needs to fit the model in such way that it runs with
the whole formula structure (~ time, ~ metier - 1) for the data in which the factor is present
(in this case commercial and combined model), and with a subsetted formula structure (~ time)
for the data in which the factor does not appear (in this case the survey model). This can be done within a simple *ifelse* statement as shown in the examples above**
***