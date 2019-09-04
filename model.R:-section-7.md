### Section 7: TMB processing

As soon as you went through all data pre-processing from the previous sections, you can finally start to set-up the data and parameters entries that are necessary to optimize and minimize the LGNB model within TMB.

But before actually starting with the TMB data/parameter processing, you will first need to translate your spatial grid into a sparse matrix - this is of **utmost** importance for the spatial correlation computation. 

Also, as the LGNB model is entirely built within a C++ file, you will need to compile and load it within your R environment. 

You can do this fairly quick, as shown below:


````R
# 7) TMB processing
#~~~~~~~~~~~~~~~~~~~

# 7.1) Sparse matrices for GMRF: Q = Q0+delta*I
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Q0 <- -attr(gr,"pattern")
diag(Q0) <- 0
diag(Q0) <- -rowSums(Q0)
I <- .symDiagonal(nrow(Q0))



# 7.2) Complile LGNB model
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~
if(.Platform$OS.type == "windows") setwd("C:/Users/mruf/Documents/LGNB/src") #Set your own directory where the C++ is stored
compile("model.cpp")
dyn.load(dynlib("model"))
````

***

