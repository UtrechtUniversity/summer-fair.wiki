## Scope and Location
The Infection Transmission Ontology describes the domain of antimicrobial resistance.

The namespace is http://www.purl.org/infection_trans 

The Infection Transmission Ontology is registered in [BioPortal](https://bioportal.bioontology.org/ontologies/INFECTION_TRANS). You can download the ontology in multiple formats.

## Documentation
In the [HTML documentation](https://htmlpreview.github.io/?https://github.com/UtrechtUniversity/summer-fair/blob/master/docs/index.html) you can find the definition of the concepts in Infection Transmission Ontology ontology.

See the [graphic representation](../blob/master/docs/ontology/schema.png) of the ontology schema and the ontology schema in [turtle format](../blob/master/docs/ontology/trans_experiment.owl).

## Usage

### Annotate data

### Store and Query data
There are 2 options working with the triplestore:

1. Start triplestore instance and upload data file yourself
2. Use the shell script that uploads the data for you.

The automatic data upload is described in the [SUMMERFAIR-Tutorial](https://github.com/UtrechtUniversity/summer-fair/wiki/SUMMERFAIR-Tutorial#triplestore), therefore we give an example how to upload the data manually.

### Manually upload ontology file
In order to run a triplestore, we use Docker.   
To run this process in a docker container follow these steps:

* For macOS/Linux users just enter the commands in the terminal. 
* For Windows: Press Windows+R to open the Run dialog box, and then type “powershell” in the text box

1. Start docker

2. In the terminal we use the following command to open the triplestore: 

```
docker run --name fuseki -p 3030:3030 -e ADMIN_PASSWORD=1234 stain/jena-fuseki

```
Once the triplestore instance is ready, you see the following message in the terminal:

```
Server     INFO  Started 2022/03/31 13:40:00 UTC on port 3030
```
3. Go to http://localhost:3030 and log in (usrname: admin; password: 1234)

4. In the upper menu bar click on `manage datasets` -> `add new dataset`. 
   Choose the name for your dataset and click on `create dataset`.

5. Once database name is created, click on `upload data` -> `select files` and choose the file from your computer.

6. Click on query and you are ready to work with the ontology. 

As an example, you can upload the [populated_ont_B]((../blob/master/src/create_ontology/map_ontology/data/populated_ont_B.ttl)) and run the sample queries from [SPARQL](SPARQL).

NOTE: To save the file with '.ttl' extension  `Right click-> Download file as -> Save`

## Edit Ontology








