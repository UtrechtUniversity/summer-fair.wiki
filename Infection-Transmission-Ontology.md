## Scope and Location
The Infection Transmission Ontology describes the domain of antimicrobial resistance.

The namespace is http://www.purl.org/infection_trans 

The Infection Transmission Ontology is registered in [BioPortal](https://bioportal.bioontology.org/ontologies/INFECTION_TRANS). You can download the ontology in multiple formats.

## Documentation
In the [HTML documentation](https://utrechtuniversity.github.io/summer-fair/) you can find the definition of the concepts in Infection Transmission Ontology ontology.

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


## Contribute to the Ontology
We are very happy with any suggestions or contributions to improve the Infection Transmission Ontology.
The easiest way to contribute is to submit an issue, and make your comments about contents, typos or any other suggestions.
If you are comfortable with git and pull requests, you can also submit a pull request where you directly suggest changes to the content. 

1. Fork the repository and clone it locally.
2. Create a new branch in your desktop copy of this repository.
3. [Edit](#edit-the-ontology) the ontology
4. Commit the change in that branch.
5. Push that branch to your fork of this repository on GitHub
6. Submit a pull request from that branch to the main branch of the master repository.
7. If you receive feedback, make changes on your desktop and push to your branch on GitHub: the pull request will update automatically.


## Edit the Ontology
1. Install an ontology editor like [Protégé](https://protege.stanford.edu/)
2. Create a new branch in your desktop copy of this repository.
3. Open the [ontology file](../blob/master/src/create_ontology/map_ontology/infection_trans.owl) in the editor 
4. Edit the ontology in the editor
5. Export the ontology as `infection_trans.owl`
6. Commit the change in that branch
7. Push that branch to your fork of this repository on GitHub


## Update web documentation 

The documentation was created using tool [Widico](https://github.com/dgarijo/Widoco). 

The source file are located in [docs folder](https://github.com/UtrechtUniversity/summer-fair/tree/master/docs).

We advise to manually update html files as [index.html](https://github.com/UtrechtUniversity/summer-fair/blob/master/docs/index.html), [sections/description-en.html](https://github.com/UtrechtUniversity/summer-fair/blob/master/docs/sections/description-en.html), [sections/introduction-en.html](https://github.com/UtrechtUniversity/summer-fair/blob/master/docs/sections/introduction-en.html) and [sections/references-en.html](https://github.com/UtrechtUniversity/summer-fair/blob/master/docs/sections/references-en.html).

For files  as [sections/crossref-en.html](https://github.com/UtrechtUniversity/summer-fair/blob/master/docs/sections/crossref-en.html) and [sections/overview-en.html](https://github.com/UtrechtUniversity/summer-fair/blob/master/docs/sections/overview-en.html) we advise to run the [Widico](https://github.com/dgarijo/Widoco) tool and copy these files manually to a repository. 






