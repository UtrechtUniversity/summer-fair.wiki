## Ontology
An ontology is a conceptualization of a domain of interest. It describes which concepts are important in that domain, which properties they have and how they are related to other concepts. Ontologies are used as controlled vocabularies to standardize the data and knowledge within a domain.  

In our project we developed an ontology to describe the domain of antimicrobial resistance.
The ontology schema is the empty data model describing the conceptualization of the domain.
See the [graphic representation](../blob/master/docs/ontology/schema.png) of the ontology schema and the ontology schema in [turtle format](../blob/master/docs/ontology/trans_experiment.owl).


## RDF triples
Ontologies are represented using formal standards like [Resource Description Framework (RDF)](https://en.wikipedia.org/wiki/Resource_Description_Framework). RDF is a data model for metadata.  RDF can be understood by both humans and computers.

RDF metadata is composed of triple statements. An triple statement is represented by: 1) a subject, 2) a predicate and 3) an object. 
For example:
```
E.Coli - is a - Pathogen
Chicken123 - inoculationType - 'Infected'
```

## Semantically annotated data 
Data from an experiment can be described with an ontology. This adds meaning and context, i.e., metadata, to these data.
Variable names and values from the data set are mapped to concepts in the ontology schema, and subsequently converted to triple statements.
This creates an semantically annotated data set which comprises the variables and values of the data together with their context and meaning. 


## Triplestore
Triple data have a graph like structure. They are stored in special databases called [triplestores](https://en.wikipedia.org/wiki/Triplestore).
Information from a triplestore can be retrieved through semantic queries in for example, [SPARQL](https://en.wikipedia.org/wiki/SPARQL) (SPARQL Protocol and RDF Query Language). See the SPARQL page for more information and some example queries.
