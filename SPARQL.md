## SPARQL
[SPARQL](https://www.w3.org/TR/rdf-sparql-query/) is an RDF query language.
In RDF data all schema level information, like the relationships between concepts or their properties, is explicitly defined
and accessible through SPARQL queries.

SPARQL queries consist of a three blocks:
- prefixes: namespaces of the vocabularies used in the query (will make the quer more readable)
- query:
    - SELECT: variables to appear in the query result
    - WHERE:  triple patterns to match against the data graph

The following SPARQL query retrieves all infected chickens in the data set for dataset [populated_ont_B]((../blob/master/src/create_ontology/map_ontology/data/populated_ont_B.ttl)):

```
PREFIX       : <http://www.semanticweb.org/trans_experiment#>


SELECT ?chicken ?chickenID
       
WHERE
  {
    ?chicken :id ?chickenID.
    ?chicken :inoculationStatus 'I' . # 'I' in the dataset stand for 'Inoculated' 
  }

```

The SPARQL query retrieves host's id, experiment day and sample result, where sample has '+' in sample result

```
PREFIX : <http://www.semanticweb.org/trans_experiment#> 
SELECT  ?ex_day  ?host_id ?sample_result
WHERE {
?Experiment   a 	:Experiment; 
	 	:experimentDay 	?ex_day; 
                   :hasMeasurement 	?Measurement. 
?Measurement    a 	:Measurement; 
	    :hasHost 	?Host; 
		    :hasSample ?Sample. 
?Host  :id 	?host_id.
?Sample :hasResult ?sample_result; 
FILTER(strStarts(?sample_result,'+')) }


```
The SPARQL query retrieves host's id, experiment day, sample result and pathogen name, where sample has '+' in sample result and pathogen was detected.

```
PREFIX : <http://www.semanticweb.org/trans_experiment#>

SELECT ?ex_day ?group ?host_id ?sample_result ?pathogen_name WHERE {
  ?Experiment a :Experiment;
              :experimentDay ?ex_day;
              :hasMeasurement ?Measurement.

  ?Measurement a :Measurement;
               :hasHost ?Host;
               :hasSample ?Sample.
               
  ?Host :id ?host_id;                  
        :locatedIn ?Env.
        
  ?Env  :groupNumber ?group.
  
  ?Sample :hasResult ?sample_result;
          :hasPathogen ?Pathogen.

  ?Pathogen :name ?pathogen_name 

FILTER(strStarts(?sample_result,'+') && ?pathogen_name!= "") 
}
```

The query that we run for the [tutorial](SUMMERFAIR-Tutorial) can be found in [Query.R](../blob/master/src/R/Query.R).