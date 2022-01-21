
Mapping file allows us to populate ontology schema with instances (data from the transmission datasets). Each column of the data set represents a property of an ontology schema class. Mapping file is in the [yaml format](https://en.wikipedia.org/wiki/YAML).  

Research has to fill in the mapping file: for existing property of the ontology after the colon (:) specify the column name. The template of the file is located in [mapping_file.yaml](../bloob/mapping_script/src/create_ontology/map_ontology/mapping_file.yml). 

##### Table of Contents  
[Prerequisites](#Prerequisites)

[Data preprocessing](#Datapreprocessing) 

[Mapping file](#Mappingfile)  

[Create semantically annotated dataset](#Createsemanticallyannotateddataset)





## Prerequisites

### Docker 

To create the mapping file research need to run [Docker](https://en.wikipedia.org/wiki/Docker_(software)). We use Docker to package our application and install for research all the necessary software and libraries. Researcher do not need to install Python, R, etc., instead only Docker is used. 

Installation instructions depends on the operating system and can be found [here](https://docs.docker.com/get-docker/). 




## Data preprocessing 

Before running the application, the dataset should be in the right format.  

* All columns should have unique names:


| Animal_id | Sample1| Sample1|
| ------------- | ------------- |---|
| 12345  | +  | E.Coli |

Should change to: 

| Animal_id | Sample1| Sample1_pathogen|
| ------------- | ------------- |---|
| 12345  | +  | E.Coli |


* Column names do not have any information,
such as day of sampling 
  
| Animal_id | Sample1| Sample1|
| ------------- | ------------- |---|
|   | ExperimentDay  | 1|
| 12345  | +  | E.Coli |

Should change to: 

| Animal_id |Sample1_day| Sample**1**| Sample**1**|
| ------------- | ----| ------------- |---|
| 12345 | 1 | +  | E.Coli | 


* Column names do not have any information, such as day of sampling (Optional)

| Animal_id | Sample**1**| Sample**1**|
| ------------- | ------------- |---|
| 12345  | +  | E.Coli |

Should change to: 

| Animal_id |Sample1_day| Sample**1**| Sample**1**|
| ------------- | ----| ------------- |---|
| 12345 | 1 | +  | E.Coli | 

* If there is also hour of experiment (meaning we have 2 measurements per one day) the new additional columns should be added.

| Animal_id |Sample1_09:00| Sample1_16:00|
| ------------- | ----| ------------- |
| 12345 | - | +  |

Should change to: 

| Animal_id | Sample1_day| Sample1_hour| Sample1_result | Sample2_day| Sample2_hour| Sample2_result|
| ------------- | ------------- |---|  ------------- |---|  ------------- |---|
| 12345  | 1  | 09:00 |  - | 1| 16:00 | +|


## Mapping file
Ontology schema has 4 main classes: Experiment, Measurement, Host and Environment. 

In some cases, we can have multiple columns representing one property, for example multiple swab results. In the dataset the columns should have ordered number (swab1, swab2, .., swab16) and in the mapping file it can be represented as 'swab.&ast;' . The notation of '.&ast;' represents that there are multiple columns that fits that patter and it differs by natural ordered number.

Measurement class represents any type of measurement during the experiment (swab sample, bootsock sample, weight of host or weight of swab). If in the dataset we have more than one type of Measurement, then in the mapping template we need to copy all its attributes of the Measurement class. See the example


## Create semantically annotated dataset

To populate our ontology schema with data from the dataset we need to exacute the following commands: 

*	For mac users just enter terminal. 
*	For Windows: Press Windows+R to open the Run dialog box, and then type “powershell” in the text box


1.	Start docker 
2.	Go to the  folder src/create_ontology/map_ontology

3.	Build the image:
      `docker build -t mapscript .`
        



4.	Run the container. Note: here you need to pass arguments for the script (**--config** - mapping script and **--filename** - dataset file (.csv or .xlsx))
`docker run --name algorithm -v  $(pwd)/data:/map/data mapscript  --config mapping_file.yml --filename  FILE_NAME_HERE`

