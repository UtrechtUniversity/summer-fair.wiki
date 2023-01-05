## Mapping file 

Mapping file is used to map the data from the dataset to the ontology schema. Mapping file represents a [.yaml](https://en.wikipedia.org/wiki/YAML) file, that researcher needs to fill in.
The mapping file template provides the concepts of the ontology with their properties. The researchger needs to write the column headers from the dataset to the corresponding concept properties.
The empty mapping file template can be found here [mapping file template](../blob/master/src/create_ontology/map_ontology/mapping_file.yml). 

### Structure 

YAML file, which also includes json file, is a file format often used to specify configurations. In YAML file indentation plays and important role. With indentation, we specify the nesting in the file.
YAML file consists of `keys` and `values` and the format of a line is `key: value`, where value can again be a key-value pair.

For example, in the mapping file we have 2 fields (keys) that are on the same level: 
```
required: 
merge_spreadsheets_on:
```
The equivalent of example in JSON format:
```
{
  "required": null,
  "merge_spreadsheets_on": null
}
```
However, if we want to specify the structure of the ontology schema, we need to indent the whole block below for keys that belong to the schema.
```
ontology_schema:
  Experiment:
    experimentID: 
    experimentDay:
      -
```
The corresponding conent in JSON format:
```
{
  "ontology_schema": {
    "Experiment": {
      "experimentID": null
      "experimentDay": [
        null
      ]
    }
  }
}
```
The key `Experiment` is under the key `ontology_schema`. This way we have specified that this concept belongs to key `ontology_schema`.
The same hold for property `experimentID`. It is only specified for concept `Experiment`. 

**Note** that for property of Experiment `experimentDay` we idented the values and added dash `-`. In YAML it specifies a **list** (`[' ',' ']`). The property `experimentDay` expects a list of values. It can be clearly seen in the JSON verison. 
See the [example mapping file](../blob/master/data/examples/sample2_mapping.yml).


### Content 

The mapping file helps us to correctly map the data from the dataset to ontology and manipulate the dataset.
It has important keys: 

- `required` - specifies the files that is required to be present on each row of the dataset. For example, `animalID`. If the row doesn't have `animalID` value, we skip processing this row.
- `merge_spreadsheets_on` - if we have workbook with multiple sheets, we can merge them in one. In this case we need to specify which column headers repeats or can be used to merge spreadsheets. 
- `meta_data` - #TODO 
- `update_values` - allows to to update the values in a cell of a specific columns. Consider the example:
  ```
  update_columns:
   - 'column_name': swab.*,
     'values': {'1': ['+','+?'], '0': ['-','-*?','-*']}
                
  ```
  In this case, for each cell in column with column header that starts with swab and ends with any number (swab1, swab34) we change the values of `+` and `+?` to `1` and `-`,`-*?` and `-*` to `0`. The result of the swab is now represented by `1` and `0`. 
- `ontology_schema` - provides all the concepts from the ontology in a form of list. The [ontology schema](https://github.com/UtrechtUniversity/summer-fair/blob/master/docs/ontology/schema.png) is as following: 
    [[https://github.com/UtrechtUniversity/summer-fair/blob/master/docs/ontology/schema.png|alt=octocat]]
    
    For example, in the mapping file we have class Experiment and all its properties: 
    
    ```buildoutcfg
    Experiment:
      experimentID: 
      experimentDay:
       -
      type:
      reperirion:
      studyDesign:
        ```


## Ontology schema 




