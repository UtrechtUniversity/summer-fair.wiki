## Ontology
An ontology is a conceptualization of a domain of interest. It describes which concepts are important in that domain, which properties they have and how they are related to other concepts. Ontologies are used as controlled vocabularies to standardize the data and knowledge within a domain.  

The ontology schema is the empty data model describing the conceptualization of the domain.


## RDF triples
Ontologies are represented using formal standards like [Resource Description Framework (RDF)](https://en.wikipedia.org/wiki/Resource_Description_Framework). RDF is a data model for metadata.  RDF can be understood by both humans and computers.

RDF metadata is composed of triple statements. An triple statement is represented by: 1) a subject, 2) a predicate and 3) an object. 
For example:
```
E.Coli - is a - Pathogen
Chicken123 - inoculationType - 'Infected'
```

## URI namespace and prefix
Ontologies have a namespace, an identity space on the internet that is controlled by the authors. These namespaces have the form of a [Uniform Resource Identifier](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier). All concepts in the ontology are 
described with their own URI.

URIs enable concepts of the ontology to be found on the web. URIs are global and unique identifiers. This means that when any two terms anywhere on the web have the same URI, they are referring to the same concept.

Domain names may change or dissapear over time. To ensure the sustainability of your ontology it is recommended to use a permanent URI service like [purl.org]() or [](). These services create a proxy URI which can then be redirected to wherever the ontology is stored at any point in time. If the ontology is moved, you just have to update its location without changing its permanent URI.

For our Infection Transmission Ontology the namespace and concept URIs look like:
```
http://www.purl.org/infection_trans 
http://www.purl.org/infection_trans#Pathogen
http://www.purl.org/infection_trans#inoculationType    
```

## Semantically annotated data 
Data from an experiment can be described with an ontology. This adds meaning and context, i.e., metadata, to these data.
Variable names and values from the data set are mapped to concepts in the ontology schema, and subsequently converted to triple statements.
This creates an semantically annotated data set which comprises the variables and values of the data together with their context and meaning. 


## Triplestore
Triple data have a graph like structure. They are stored in special databases called [triplestores](https://en.wikipedia.org/wiki/Triplestore).
Information from a triplestore can be retrieved through semantic queries in for example, [SPARQL](https://en.wikipedia.org/wiki/SPARQL) (SPARQL Protocol and RDF Query Language). See the SPARQL page for more information and some example queries.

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