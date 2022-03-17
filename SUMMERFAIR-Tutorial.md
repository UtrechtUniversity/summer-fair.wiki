
##### Table of Contents  

[Introduction](#Introduction)
- [Purpose of this tutorial](#Purpose-of-this-tutorial)
- [Prerequisites](#Prerequisites)

[Data preparation and mapping](#Part-I-Data-preparation-and-mapping)
- [Data preprocessing](#Data-preprocessing) 
- [Mapping file](#Mapping-file)  
- [Create semantically annotated dataset](#Create-semantically-annotated-dataset)

[Analyses](#Part-II-Analyses)
- [Triplestore](#Triplestore)
- [Algorithm](#Algorithm)


# Introduction 
Data sets on transmission experiments may vary in format, structure, syntax and semantics. It is difficult to combine these heterogeneous data sets, for example, to do reanalysis and meta-analysis. In the [SUMMERFAIR project](SUMMERFAIR) we integrate existing data sets on transmission experiments by using [semantic web technologies](Ontology).

We developed an [ontology](../blob/master/docs/ontology) that describes the main concepts and relations in the domain of transmission. By mapping existing data sets to the concepts in the ontology, the data sets are standardized and can be combined. The mapped data sets are represented as linked data triples.

## Purpose of this tutorial
In this tutorial we will show step by step how we integrate the datasets. In addition, we show how you can query and analyze the integrated datasets.


## Prerequisites
You need some knowledge of the terminal (command line) to follow this tutorial.
You will use basic commands like `cd`, `cp` and specify paths to files on your system. 

**Repository**
Clone or download this repository
In this tutorial we will use the example data sets and mapping file that are included in the repository.

**Docker**
Make sure you have installed [Docker](https://en.wikipedia.org/wiki/Docker_(software)).
Installation instructions depend on the operating system and can be found [here](https://docs.docker.com/get-docker/). 

Note: For **Windows users** you might need install the linux kernel. If you follow the docker installation instructions, it redirects you to the page where you can install it. 

We use Docker to package our application and install all the necessary software and libraries. 
You do not need to install any other software. 


# Part I: Data preparation and mapping
## Data preprocessing 
The example [data set](../blob/master/data/examples/sample1_original.csv) is in tabular format  
The columns in this dataset will be mapped to concepts in the ontology. In order to perform this mapping the dataset should be in the right format.

This implies that:
- column headers have unique, meaningful names
- column headers consist of a single row
- preferably, single column headers are related to a single variable
- if multiple column headers are related to a single variable, these should be a consecutive sequence

The example files show how the [original data set](../blob/master/data/examples/sample1_original.csv) is converted to a [preprocessed data set](../blob/master/data/examples/sample1_modified.csv).


## Mapping file
In order to transform the transmission dataset in .xlsx or .csv format to the ontology (semantically annotated dataset) we use the mappings. Mappings  are represented in [yaml format](https://en.wikipedia.org/wiki/YAML) and specify which property from ontology schema has a corresponding column header in the dataset.

The [ontology](../blob/master/src/create_ontology/map_ontology/trans_ont.owl) is an empty data model, which comprises the main classes in the domain, the properties and the relations between these concepts.
Important classes in our ontology are **Experiment**, **Measurement**, **Host** and **Environment**.

The columns in a data set with the right format are mapped to the concepts in the ontology. 
The mapping is specified in a yaml file, see the [example mapping file](../blob/master/data/examples/sample1_mapping.yml). 
Note that in some cases, a consecutive sequence of columns can be mapped to one concept, for example multiple sample results. 
In the mapping file this is expressed as '.&ast;' 

The main class in the ontology is the **Measurement** class.
It represents any type of measurement during the experiment (e.g. swab sample, bootsock sample, weight of host or weight of swab). 
If the dataset contains more than one type of Measurement, then in the mapping template we need to copy all its attributes of the Measurement class. 
See the [example mapping file](../blob/master/data/examples/sample2_mapping.yml) for the [example dataset](../blob/master/data/examples/sample2.csv).


The empty mapping file template can be found here [mapping file template](..blob/master/src/create_ontology/map_ontology/mapping_file.yml) and needs to be filled in by a reseacher. 
## Create semantically annotated dataset
The mapping file is used in a python script to automatically create instances and populate the ontology.
The created instances are represented as [RDF triples](Ontology), i.e. a semantically annotated data set, in the output folder.

Save both the mapping file and the dataset either in `data/examples folder` or in `create_ontology/map_ontology/` as only these folders are visible to docker. 

To run this process in a docker container follow these steps:

* For macOS/Linux users just enter the commands in the terminal. 
* For Windows: Press Windows+R to open the Run dialog box, and then type “powershell” in the text box

1. Start docker

2. Open the terminal at the root folder. Or open the terminal and go to root folder.
```
# Check if you are in the root folder. Execute the following command:
$ pwd

# The last mentioned folder in the path should be summer-fair
$ YOUR_PATH/summer-fair
```

3. Build the image using the Dockerfile located in **src/create_ontology/map_ontology/**. This takes about 15-30 seconds.
```
$ docker build . -t mapscript -f src/create_ontology/map_ontology/Dockerfile 
```
4.	Run the container. Note: here you need to pass arguments for the script (**--config** - mapping file and **--filename** - dataset file (.csv or .xlsx))

```
$ docker run --name algorithm -v  "$(pwd)/src/create_ontology/map_ontology/data:/map/data" mapscript  --config PATH_TO_MAP_FILE --filename  PATH_TO_DATA
```
For this tutorial use:
```
# Same command with paths to the example files
$ docker run --name mapping -v  "$(pwd)/src/create_ontology/map_ontology/data:/map/data" mapscript  --config mapping_datasetB.yml  --filename  final_decision_swabs.xlsx 

```
5.  As the result the semantically annotated dataset with filename `populated_ont.ttl` should be create in folder `/src/create_ontology/map_ontology/data`You can check if the file is created. `ls` allows you to check the content of the folder without entering the folder. 
You still stay at root folder.
```

$ ls src/create_ontology/map_ontology/data/
```
**Note**:

You build the docker **image** with `docker build` command and can rerun it multiple times. However `docker run --name some_name` build the **container** and you can only run it once. If you want to rerun the container with the same name you first need to remove it, otherwise you need to change the container name. 

You can remove docker image or container through interface or with the following commands:
```
# Remove docker container by name 
$  docker rm NAME_OF_CONTAINER

# Remove all docker container 
$ docker rm -f $(docker ps -a -q) 

# Remove image by name
$  docker rmi NAME_OF_IMAGE

# Remove all docker images 
$ docker rmi -f $(docker images -aq)

# For our example we can remove the container and image that create the ontology 
$ docker rm  mapping
$ docker rmi mapscript

```

# Part II Analyses

In this section we run the analyses. In order to work with the semantically annotated dataset we place it to triplestore. The local algorithm retrieves the data from the triplestore using [SPARQL](SPARQL).

## Triplestore 

Triplestore is a database for data in triple format. A triplestore allows us to store our data and retrieve it through semantic queries.

In the script [docker_triplestore.sh](https://github.com/UtrechtUniversity/summer-fair/blob/master/src/R/docker_triplestore.sh) the first step is to upload data to the triplestore. 
Our triplestore of choice is [Apache Jena Fuseki](https://jena.apache.org/documentation/fuseki2/). 
In the shell script `docker_triplestore.sh` we upload the ontology file that is stored in `/src/create_ontology/map_ontology/data` to `mydataset` database in the triplestore. 

**For Windows**:
```
# You need still be in the root folder
YOUR_PATH/summer-fair

# Creates dockers for triplestore and runs R algorithm
./src/R/docker_triplestore.sh 

```

**For macOS, Linux:**
```
# You need still be in the root folder
$ YOUR_PATH/summer-fair

# Granting permission to run the file
$ chmod +x src/R/docker_triplestore.sh 

# Creates dockers for triplestore and runs R algorithm
$ sh src/R/docker_triplestore.sh 
```

Once the docker container is running you go to http://localhost:3031 and access and query the ontology using Apache Fuseki UI. (username: admin, password: admin). 

For this tutorial we have uploaded the other [semantically annotated dataset](../blob/master/src/create_ontology/map_ontology/data/populated_ont_A.ttl) to triplestore that is hosted on http://localhost:3030. 


## Algorithm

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
source("DataManipulationRules.R")    #Data manipulation rules are pre- or user defined
source("LocalAlgorithm.R")           #Estimation methods
source("GlobalAlgorithm.R")          #
source("Query.R")                    #Query function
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
Rules can be written by a user following the principle of the rules as shown in [`DataManipulationRules.R`](https://github.com/UtrechtUniversity/summer-fair/blob/master/src/R/DataManipulationRules.R).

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
### Output of local algorithm into meta analysis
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