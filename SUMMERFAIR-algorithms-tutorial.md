# Introduction
## Transmission parameters
- What are transmission parameters?
- Why would you want to know these?
- Some other terminology (i.e. Final Size & time series)
- What data are used?

## Procedure to estimate transmission parameters
- Decide what animals are infected or recovered
- Final size distribution
- Time series
- Local estimation 
- Combine estimations

## Use of the [Infection Transmission Ontology](https://bioportal.bioontology.org/ontologies/INFECTION_TRANS)
The use of the ontology is flexible and researchers can write their own analyses scripts or algorithms. Nevertheless the SUMMERFAIR project also provides a set of predefined (but adaptable) algorithms. The algorithms are divided into local algorithms run locally with the data owner producing aggregated measures, and a global algorithm which is a meta-analysis. 
The local algorithms exist of 
1. data manipulation rules to transform queried data such that transmission parameters can be substracted (for example interpretation of positive and negative samples to obtain numbers of susceptible, infectious, recovered and cases). 
2. an estimation procedure (for example a glm) 

# Local Algorithm

In this tutorial we will use an algorithm which transforms the queried data such that it can be used in a generalized linear model to estimate the transmission coefficient. This is coded in R and you will need R-scripts in the folder `./src/R`. 

The R-script [`TutorialAlgorithmDocker.R`](../blob/master/src/R/TutorialAlgorithmDocker.R) contains a full example in which the local algorithm is used on two data sets and combined using a meta-analysis. The script is adapted to be run in Docker container, do not try to run it in Rstudio. In case you would like to run the script in Rstudio, analyze each step of algorithm and check environmental variables, then use [`TutorialAlgorithms.R`](../blob/master/src/R/TutorialAlgorithms.R).

```
# Run R script within r-studio container 

$ docker build -t rproject . -f src/R/Dockerfile  # installing R and the libraries takes about 4 minutes

$ docker run --name algorithm_combined -v  "$(pwd)/src/R:/usr/local/src/myscripts"  rproject
```
### Sourcing required R-scripts
The script [`TutorialAlgorithmDocker.R`](../blob/master/src/R/TutorialAlgorithmDocker.R), that we run in docker container, sources the following R scripts:
```
# source required R scripts  ####
# scripts should be in subfolder "src/R" 
source("DataInterpretationRules.R")    #Data interpretation rules are pre- or user defined
source("LocalAlgorithm.R")             #Estimation methods
source("GlobalAlgorithm.R")            #
source("Query.R")                      #Query function
```

### Loading a data set
The `get.data` function runs the query in [`src/R/Query.R`](../blob/master/src/R/Query.R) on the populated ontology in the triplestore. Data set 'mydataset' is located  in [http://localhost:3031/mydataset](http://localhost:3031/mydataset). 
In this example we are working with two triplestores, that both have dataet called 'mydataset', however note that they dont share the data.
```
# get data ####
dataA<- get.data("http://localhost:3031/mydataset")
dataB<- get.data("http://localhost:3030/mydataset")
```

### Rules for data transforms
The values of `measurement` or `result` contain information whether an individual is positive or negative for the pathogen of interest. 
The function `analyseTransmission` requires a "rule" to transform data into infection states (susceptible =0, latent =1, infectious =2 and recovered =3). The rule determines based on a sequence of values of an animal for each sampling time whether it is positive or negative. 
Rules used in this tutorial are:
* rule.sinceany.cutoff: Determine negative and positive by a cut-off (to be specified as parameter `cutoff`). All sampling times are considered positive after first positive 
* rule.sinceany.recode: Determine negative and positive by a code (to be specified as parameter `codesposnegmiss`). All sampling times are considered positive after first positive 
Rules can be written by a user following the principle of the rules as shown in [`DataInterpretationRules.R`](https://github.com/UtrechtUniversity/summer-fair/blob/master/src/R/DataInterpretationRules.R).

### Estimation
Before running the estimation function, we need to check the data and choose the `var.id` ('sample_result' or 'sample_measure'), `rule` (rule.sinceany.cutoff or  rule.sinceany.recode) and `contlor` ( '0' or '') variables in get.local.trasmission() function:
```
get.local.transmission <- function(dataA){

  var.id = ifelse(all(is.na(dataA$sample_measure)), c("sample_result"), c("sample_measure"))
  control = ifelse(any(grepl('0',dataA$treatment)),"0","")
  rule = ifelse(all(is.na(dataA$sample_measure)), rule.sinceany.recode, rule.sinceany.cutoff)
  ...
```
Once all the variables are assigned, we can run the estimation calculations: 

```
# Function that runs analysis over the datasets

analyseTransmission(inputdata = dataA, #data set
     rule = rule, #rule to determine infection status . For example, rule.sinceany.cutoff or  rule.sinceany.recode
     var.id = var.id,  #variable defining infection status ('sample_result' or 'sample_measure')
     method = "glm", #estimation method 
     cutoff = 0, #cutoff value for infection status
     codesposnegmiss = c("+","-","NA"), #values determining infection status pos, neg of missing
     preventError = TRUE, #TRUE = remove entries with > 1 case but FOI = 0
     covars = "treatment", #co variants
     reference = "control", #reference category for multivariable estimation
     control = control))   #value of control treatment
                  }
```
# Output of local algorithm into meta analysis
Output of this analysis is the S3 Object produced by the function `glm`. These can be combined in the global algorithm performing a meta analysis.
```
#combine estimates of control group with standard meta-analysis techniques ####
metaana <- combine.estimates.glm(list(localA,localB),
                             select.treatment = "control") 
print(metaana)
forest.meta(metaana)
funnel.meta(metaana,studlab=TRUE,contour = c(0.9, 0.95, 0.99))
```

As the result in folder `src/R` we can see the 'CombinedResult.png' plot for the combined analysis of two studies. 