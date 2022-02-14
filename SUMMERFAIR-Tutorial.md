
##### Table of Contents  

[Introduction](#Introduction)

[Purpose of this tutorial](#Purpose of this tutorial)

[Prerequisites](#Prerequisites)

[Data preprocessing](#Datapreprocessing) 

[Mapping file](#Mappingfile)  

[Create semantically annotated dataset](#Createsemanticallyannotateddataset)


## Introduction 


Data of transmission of infections in animals and humans enables the quantification of crucial parameters, e.g. . Each dataset is often only a small set of observations. 
In SUMMERFAIR project we reuse and combine existing data sets to increase precision and reduce the need for repetition of experiments.
To reuse of transmission datasets by FAIR data principles, we developed a shared vocabulary (i.e. domain-ontology) and a workflow enabling reuse and combination of transmission data.

Ontology is a conceptualization of the domain of interest. In this tutorial we call ontology schema the ontology without actual experiment data. See the [graphic representation](../blob/master/docs/ontology/schema.png) of ontology schema  and the ontology schema in [turtle format](../blob/master/docs/ontology/trans_experiment.owl).

In order to transform the transmission dataset in .xlsx or .csv format to the ontology (semantically annotated dataset) we use the mappings. Mappings  are represented in [yaml format](https://en.wikipedia.org/wiki/YAML) and specify which property from ontology schema has a corresponding column header in the dataset.
## Purpose of this tutorial

In this tutorial we go through each step of our workflow: preprocess the dataset, fill in mapping file, create populated ontology, run the algorithm.

This tutorial allows us to update the data format and make it reusable. We run the algorithm and get the aggregated result, which later we can combine with results from other research universities. 

Research needs knowledge of basic work with terminal (command line), as `cd`, `cp` and specify path to the file based on the operating system. 

### Prerequisites
**Repository**

Clone or download this repository

**Docker**


To create the mapping file research need to run [Docker](https://en.wikipedia.org/wiki/Docker_(software)). We use Docker to package our application and install for research all the necessary software and libraries. Researcher do not need to install Python, R, etc., instead only Docker is used. 

Installation instructions depends on the operating system and can be found [here](https://docs.docker.com/get-docker/). 




## Data preprocessing 

The columns in the dataset will be mapped to concepts in the ontology. In order to perform this mapping the dataset should be in the right format.

This implies that:
- column headers have unique, meaningful names
- column headers consist of a single row
- preferably, single column headers are related to a single variable
- if multiple column headers are related to a single variable, these should be a consecutive sequence

The example files show how a [raw data set](../blob/mapping_script/src/create_ontology/map_ontology/data/sample1_original.xlsx) is converted to a [preprocessed data set](../blob/mapping_script/src/create_ontology/map_ontology/data/sample1_modified.xlsx).


## Mapping file
The [ontology schema](../blob/mapping_script/src/create_ontology/map_ontology/trans_ont.owl) can be considered an empty data model.
It comprises the main classes in the domain, the properties and the relations between these concepts
The main classes in our ontology are Experiment, Measurement, Host and Environment.

The columns in the data set are mapped to the concepts in the ontology schema. 
The mapping is specified in a yaml file, see the [example file](../blob/mapping_script/src/create_ontology/map_ontology/data/sample1_mapping.yml). 
Note that in some cases, a consecutive sequence of columns can be mapped to one concept, for example multiple swab results. 
In the mapping file this is expressed as '.&ast;' 

The main class in the ontology is the Measurement class.
It represents any type of measurement during the experiment (swab sample, bootsock sample, weight of host or weight of swab). 
If the dataset contains more than one type of Measurement, then in the mapping template we need to copy all its attributes of the Measurement class. 
See the [example](../blob/mapping_script/src/create_ontology/map_ontology/data/sample2_mapping.yml) for [dataset](../blob/mapping_script/src/create_ontology/map_ontology/data/sample2.xlsx).


## Create semantically annotated dataset
The mapping file is used in a python script to automatically create instances and populate the ontology.
The created instances are represented as RDF triples, i.e. semantically annotated data set, your  in the output folder.
To run this process in a docker container follow these steps:

* For mac/linux users just enter the commands in the terminal. 
* For Windows: Press Windows+R to open the Run dialog box, and then type “powershell” in the text box

1. Start docker *is this necessary?

2. Go to the mapping folder
```
$ cd src/create_ontology/map_ontology
```
3. Build the image. This may take a wile
```
$ docker build -t mapscript .
```
4.	Run the container. Note: here you need to pass arguments for the script (**--config** - mapping file and **--filename** - dataset file (.csv or .xlsx))

```
$ docker run --name algorithm -v  $(pwd)/data:/map/data mapscript  --config PATH_TO_MAP_FILE --filename  PATH_TO_DATA

# Same command with paths to the example files
$ docker run --name algorithm -v $(pwd)/data:/map/data mapscript --config result_new.yml --filename data_maldi_UU_2_updated.xlsx

```

