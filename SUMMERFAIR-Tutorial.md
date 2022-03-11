
##### Table of Contents  

[Introduction](#Introduction)

[Purpose of this tutorial](#Purposeofthistutorial)

[Prerequisites](#Prerequisites)

[Data preprocessing](#Datapreprocessing) 

[Mapping file](#Mappingfile)  

[Create semantically annotated dataset](#Createsemanticallyannotateddataset)

[Local algorithm ](#Localalgorithm )


# Introduction 
Data sets on transmission experiments may vary in format, structure, syntax and semantics. It is difficult to combine these heterogeneous data sets, for example, to do reanalysis and meta-analysis. In the [SUMMERFAIR project](SUMMERFAIR.md) we integrate existing data sets on transmission experiments by using semantic web technologies.

We developed an [ontology](Ontology.md) that describes the main concepts and relations in the domain of transmission. By mapping existing data sets to the concepts in the ontology, the data sets are standardized and can be combined. The mapped data sets are represented as linked data triples.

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

We use Docker to package our application and install all the necessary software and libraries. 
You do not need to install any other software. 

# Part I: Data preparation and mapping
## Data preprocessing 
The example [data set](../blob/mapping_script/src/create_ontology/map_ontology/data/sample1_original.xlsx) is in tabular format  
The columns in this dataset will be mapped to concepts in the ontology. In order to perform this mapping the dataset should be in the right format.

This implies that:
- column headers have unique, meaningful names
- column headers consist of a single row
- preferably, single column headers are related to a single variable
- if multiple column headers are related to a single variable, these should be a consecutive sequence

The example files show how the [original data set](../blob/mapping_script/src/create_ontology/map_ontology/data/sample1_original.xlsx) is converted to a [preprocessed data set](../blob/mapping_script/src/create_ontology/map_ontology/data/sample1_modified.xlsx).


## Mapping file
In order to transform the transmission dataset in .xlsx or .csv format to the ontology (semantically annotated dataset) we use the mappings. Mappings  are represented in [yaml format](https://en.wikipedia.org/wiki/YAML) and specify which property from ontology schema has a corresponding column header in the dataset.

The [ontology](../blob/mapping_script/src/create_ontology/map_ontology/trans_ont.owl) is an empty data model, which comprises the main classes in the domain, the properties and the relations between these concepts.
Important classes in our ontology are **Experiment**, **Measurement**, **Host** and **Environment**.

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
The created instances are represented as [RDF triples](Ontology.md), i.e. a semantically annotated data set, in the output folder.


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

# Part II Analyses

In this section we run the analyses. In order to work with the semantically annotated dataset we place it to triplestore. The local algorithm retrieves the data from the triplestore using SPARQL([Wikipedia link](https://en.wikipedia.org/wiki/SPARQL))

## Triplestore 

Triplestore is a database for data in triple format. A triplestore allows us to store our data and retrieve it through semantic queries.

In the script [docker.sh](https://github.com/UtrechtUniversity/summer-fair/blob/mapping_script/src/fuseki/docker.sh) the first step is to upload data to the triplestore. 
Our triplestore of choice is [Apache Jena Fuseki](https://jena.apache.org/documentation/fuseki2/). 
In the shell script `docker.sh` we upload the ontology file that is stored in `/src/create_ontology/map_ontology/data` to `mydataset` database in the triplestore. 


```
# Make sure you are in the root folder
$ YOUR_PATH/summer-fair

# Granting permission to run the file
$ chmod +x ./src/fuseki/docker.sh 

# Creates dockers for triplestore and runs R algorithm
$ sh ./src/fuseki/docker.sh 
```

Once the docker container is running you go to http://localhost:3030/mydataset you can access and query the ontology using Apache Fuseki UI.

Comment: should we add query examples? 

### Algorithm
Comment:
Here we write what algorithm will return. Do not know that yet .
I have commented out the R docker for now.