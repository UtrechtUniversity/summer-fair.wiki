
##### Table of Contents  

[Introduction](#Introduction)

[Purpose of this tutorial](#Purpose-of-this-tutorial)

[Prerequisites](#Prerequisites)

[Data preparation and mapping] (# Part I: Data preparation and mapping)

[Data preprocessing](##Data-preprocessing) 

[Mapping file](##Mapping-file)  

[Create semantically annotated dataset](##Create-semantically-annotated-dataset)

[Analyses](#Analyses )


# Introduction 

Data of transmission of infections in animals and humans enables the quantification of crucial parameters, e.g. . Each dataset is often only a small set of observations. 
In SUMMERFAIR project we reuse and combine existing data sets to increase precision and reduce the need for repetition of experiments.
To reuse of transmission datasets by FAIR data principles, we developed a shared vocabulary (i.e. domain-ontology) and a workflow enabling reuse and combination of transmission data.

Ontology is a conceptualization of the domain of interest. The data in the ontology is stored in triples (**subject -> predicate -> object**). For example, **E.Coli -> isA -> Pathogen** or **Chicken123 -> inoculationType -> 'Inoculated'**. In this tutorial we call the ontology schema the ontology without actual experiment data. See the [graphic representation](../blob/master/docs/ontology/schema.png) of ontology schema  and the ontology schema in [turtle format](../blob/master/docs/ontology/trans_experiment.owl).

In order to transform the transmission dataset in .xlsx or .csv format to the ontology (semantically annotated dataset) we use the mappings. Mappings  are represented in [yaml format](https://en.wikipedia.org/wiki/YAML) and specify which property from the ontology has a corresponding column header in the dataset.
## Purpose of this tutorial

In this tutorial we go through each step of our workflow: preprocess the dataset, fill in mapping file, create populated ontology, run the algorithm.

This tutorial allows us to update the data format and make it reusable. We run the algorithm and get the aggregated result, which later we can combine with results from other research universities. 

Research needs knowledge of basic work with terminal (command line), as `cd`, `cp` and specify path to the file based on the operating system. 

### Prerequisites
**Repository**

Clone or download this repository

**Docker**


To create the mapping file you need to run [Docker](https://en.wikipedia.org/wiki/Docker_(software)). 
We use Docker to package our application and install for researchers all the necessary software and libraries. Researchers do not need to install Python, R, etc., instead only Docker is used. 

Installation instructions depends on the operating system and can be found [here](https://docs.docker.com/get-docker/). 

# Part I: Data preparation and mapping
## Data preprocessing 

The columns in the dataset will be mapped to concepts in the ontology. In order to perform this mapping the dataset should be in the right format.

This implies that:
- column headers have unique, meaningful names
- column headers consist of a single row
- preferably, single column headers are related to a single variable
- if multiple column headers are related to a single variable, these should be a consecutive sequence

This [raw data set](../blob/mapping_script/src/create_ontology/map_ontology/data/sample1_original.xlsx) is converted to a [preprocessed data set](../blob/mapping_script/src/create_ontology/map_ontology/data/sample1_modified.xlsx). 


## Mapping file
The [ontology](../blob/mapping_script/src/create_ontology/map_ontology/trans_ont.owl) is an empty data model, which comprises the main classes in the domain, the properties and the relations between these concepts
The main classes in our ontology are **Experiment**, **Measurement**, **Host** and **Environment**.

The columns in a data set with the right format are mapped to the concepts in the ontology. 
The mapping is specified in a yaml file, see the [example mapping file](../blob/mapping_script/src/create_ontology/map_ontology/data/sample1_mapping.yml). 
Note that in some cases, a consecutive sequence of columns can be mapped to one concept, for example multiple sample results. 
In the mapping file this is expressed as '.&ast;' 

The main class in the ontology is the **Measurement** class.
It represents any type of measurement during the experiment (e.g. swab sample, bootsock sample, weight of host or weight of swab). 
If the dataset contains more than one type of Measurement, then in the mapping template we need to copy all its attributes of the Measurement class. 
See the [example mapping file](../blob/mapping_script/src/create_ontology/map_ontology/data/sample2_mapping.yml) for the [example dataset](../blob/mapping_script/src/create_ontology/map_ontology/data/sample2.xlsx).

## Create semantically annotated dataset
The mapping file is used in a python script to automatically create instances and populate the ontology.
The created instances are represented as RDF triples, i.e. semantically annotated data set, your  in the output folder.
To run this process in a docker container follow these steps:

* For macOS/Linux users just enter the commands in the terminal. 
* For Windows: Press Windows+R to open the Run dialog box, and then type “powershell” in the text box

1. Start docker *is this necessary?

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
$ docker run --name algorithm -v "$(pwd)/src/create_ontology/map_ontology/data:/map/data" mapscript --config result_new.yml --filename data_maldi_UU_2_updated.xlsx

```
5.  As the result the semantically annotated dataset with filename `populated_ont.ttl` should be create in folder `/src/create_ontology/map_ontology/data`You can check if the file is created. `ls` allows you to check the content of the folder without entering the folder. 
You still stay at root folder.
```

$ ls src/create_ontology/map_ontology/data/
```
# Part II: Analyses

In this section we run the analyses. In order to work with the semantically annotated dataset we place it to triplestore. The local algorithm retrieves the data from the triplestore using SPARQL([Wikipedia link](https://en.wikipedia.org/wiki/SPARQL))


**For Windows**:
```
# You need still be in the root folder
$ YOUR_PATH/summer-fair

#Creating dockers for triplestore and  runs R project - on Windows
./src/fuseki/docker.sh 
```

**For macOS, Linux:**
```
# You need still be in the root folder
$ YOUR_PATH/summer-fair

# Granting permission to run the file
$ chmod +x ./src/fuseki/docker.sh 

# Creating dockers for triplestore and  runs R project 
$ sh ./src/fuseki/docker.sh 
```

## Triplestore 

Triplestore is a database for ontologies (set of triples). Triplestore allows us to store our data and retrieve it through semantic queries.

In the script [docker.sh](https://github.com/UtrechtUniversity/summer-fair/blob/mapping_script/src/fuseki/docker.sh) first step is to upload data to the triplestore. 
The triplestore of choice is [Apache Jena Fuseki](https://jena.apache.org/documentation/fuseki2/). 
In docker.sh we upload the ontology file that is stored in `/src/create_ontology/map_ontology/data` to `mydataset` database in the triplestore. 

Once the docker container is running you go to http://localhost:3030/ you can access and query the ontology using Apache Fuseki UI. (**username**: admin ; **password**: admin)

Comment: should we add query examples? Link to some examples Yes

## Algorithm

In this tutorial we will use an algorithm which transforms the queried data such that it can be used in a generalized linear model to estimate the transmission coefficient. This is coded in R and you will need R-scripts in the folder `./src/R`. 

The R-script '[`TutorialAlgorithms.R`](https://github.com/UtrechtUniversity/summer-fair/blob/d16057a71b340df809f1f00e1712afd832fc7a55/src/R/TutorialAlgorithms.R)' contains a full example in which the local algorithm is used on two data sets and combined using a meta-analysis. 

* Open R and the file '[`TutorialAlgorithms.R`](https://github.com/UtrechtUniversity/summer-fair/blob/d16057a71b340df809f1f00e1712afd832fc7a55/src/R/TutorialAlgorithms.R)' 


### Sourcing required R-scripts
```
# source required R scripts  ####
# scripts should be in subfolder "src/R" 
source("src/R/DataManipulationRules.R")    #Data manipulation rules are pre- or user defined
source("src/R/LocalAlgorithm.R")           #Estimation methods
source("src/R/Query.r")                    #Query function
```

### Loading a data set
The `get.data` function runs the query in `src/R/Query.r` on the populated ontology in the triple store. Data set 'datasetA' is located for example in "http://localhost:3030/datasetA". 
Adapt code below to specify the name of the data set in your triplestore.
```
# get data ####
dataA<- get.data("http://localhost:3030/datasetA")
```

### Rules for data transforms
The values of `measurement` or `result` contain information whether an individual is positive or negative for the pathogen of interest. 
The function `analyseTransmission` requires a "rule" to transform data into infection states (susceptible =0, latent =1, infectious =2 and recovered =3). The rule determines based on a sequence of values of an animal for each sampling time whether it is positive or negative. 
Rules used in this tutorial are:
* rule.sinceany.cutoff: Determine negative and positive by a cut-off (to be specified as parameter `cutoff`). All sampling times are considered positive after first positive 
* rule.sinceany.recode: Determine negative and positive by a code (to be specified as parameter `codesposnegmiss`). All sampling times are considered positive after first positive 

Rules can be written by a user following the principle of the rules as shown in [`DataManipulationRules.R`](https://github.com/UtrechtUniversity/summer-fair/blob/973f15e8d84d24c6fce554eac7738bfe0bcd78a6/src/R/DataManipulationRules.R).

### Estimation
```
#run analysis over data set A
localA <- analyseTransmission(inputdata = dataA,           #data set
                              rule = rule.sinceany.cutoff, #rule to determine infection status
                              var.id = c("sample_measure"),#variable defining infection status
                              method = "glm",              #estimation method
                              cutoff = 0,                  #cutoff value for infection status
                              preventError = TRUE,         #TRUE = remove entries with > 1 case but FOI = 0
                              covars = "treatment",        #co variants 
                              reference = "control",       #reference category for multivariable estimation
                              control = "0")               #value of control treatment
#run analysis over data set B
localB<- analyseTransmission(inputdata = dataB,            #data set
                             rule = rule.sinceany.recode,  #rule to determine infection status
                             var.id = c("sample_result"),  #variable defining infection status
                             method = "glm",               #estimation method
                             codesposnegmiss = c("+","-","NA"), #values determining infection status pos, neg of missing
                             preventError = TRUE,          #TRUE = remove entries with > 1 case but FOI = 0
                             covars = "treatment",         #co variants 
                             reference = "control",        #reference category for multivariable estimation
                             control = "")                 #value of control treatment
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

Comment:
Here we write what algorithm will return. Do not know that yet .
I have commented out the R docker for now.