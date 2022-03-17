## SPARQL
[SPARQL](https://www.w3.org/TR/rdf-sparql-query/) is an RDF query language.
In RDF data all schema level information, like the relationships between concepts or their properties, is explicitly defined
and accessible through SPARQL queries.

SPARQL queries consist of a three blocks:
- prefixes: namespaces of the vocabularies used in the query (will make the quer more readable)
- query:
    - SELECT: variables to appear in the query result
    - WHERE:  triple patterns to match against the data graph

The following SPARQL query retrieves all infected chickens in the data set:

```
PREFIX       : <http://www.semanticweb.org/trans_experiment#>


SELECT ?chicken ?chickenID
       
WHERE
  {
    ?chicken :id ?chickenID.
    ?chicken :inoculationStatus 'I' . # 'I' in the dataset stand for 'Inoculated' 
  }

```

The query that we run for the [tutorial](SUMMERFAIR-Tutorial) can be found in [Query.R](../blob/master/src/R/Query.R).