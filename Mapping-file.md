## Mapping file 

Mapping file is used to map the data from the dataset to the ontology schema. Mapping file represents a [.yaml](https://en.wikipedia.org/wiki/YAML) file, that researcher needs to fill in.
The mapping file template provides the concepts of the ontology with their properties. The researcher needs to write the column headers from the dataset to the corresponding concept properties.
The empty mapping file template can be found here [mapping file template](../blob/master/src/create_ontology/map_ontology/mapping_file.yml). 

**Note** When filling in the mapping file you need to have space between colon symbol (`:`), and the string you type. For example:
`experimentID: date_of_swab` and not `experimentID:date_of_swab`. You can always check the validity of your file with [YAML validator](https://www.yamllint.com)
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
The corresponding content in JSON format:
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

**Note** that for property of Experiment `experimentDay` we indented the values and added dash `-`. In YAML it specifies a **list** (`[' ',' ']`). The property `experimentDay` expects a list of values. It can be clearly seen in the JSON version. 
See the [example mapping file](../blob/master/data/examples/sample2_mapping.yml).


### Content 

The mapping file helps us to correctly map the data from the dataset to ontology and manipulate the dataset.
It has important keys: 

- `required` - specifies the files that is required to be present on each row of the dataset. For example, `animalID`. If the row doesn't have `animalID` value, we skip processing this row.
- `merge_spreadsheets_on` - if we have workbook with multiple sheets, we can merge them in one. In this case we need to specify which column headers repeats or can be used to merge spreadsheets. 
- `meta_data` - #TODO 
- `update_values` - allows to update the values in a cell of a specific columns. Consider the example:
  ```
  update_columns:
   - 'column_name': swab.*,
     'values': {'1': ['+','+?'], '0': ['-','-*?','-*']}
                
  ```
  In this case, for each cell in a column with column header that starts with swab and ends with any number (swab1, swab34) we change the values of `+` and `+?` to `1` and `-`,`-*?` and `-*` to `0`. The result of the swab is now represented by `1` and `0`. 
- `ontology_schema` - provides all the concepts from the [ontology](https://github.com/UtrechtUniversity/summer-fair/blob/master/docs/ontology/schema.png) in a form of list.  
    
    For example, in the mapping file we have class Experiment and all its properties: 
    
    ```
    Experiment:
      experimentID: 
      experimentDay:
       -
      type:
      repetition:
      studyDesign:
  ```


## Ontology schema  
[[https://github.com/UtrechtUniversity/summer-fair/blob/master/docs/ontology/schema.png|alt=octocat]]

### Structure
In the yaml file `ontology_schema` has a nested structure. 

The concepts that are on the same level are `Experiment`, `Host` (as we require to have one host per row of data), all concepts that are directly related to `Experiment`, which are `Movement`, `Observation`, `Treatment`, `Inoculation`. In case we have information about the `Environment` of the host per row (not through the class `Movement`), then it is also on the same level with `Experiment`.

```
ontology_schema:
  Experiment: ...
  Environment: ...
  Host: ...
  Measurement: ...
  Treatment: ...
  Inoculation:
  Movement: 
```


We have concepts that depends on the other concepts. For example, we may have multiple samples per row, therefore the concept `Sample` will be under the `Measurement` it represents. 
Key `Measurement` has list of values (possibly multiple samples), therefore we use dash `-` to separate those samples.
All concepts that are related to `Measurement` (transitive relations hold), apart from Host, will be represented under it, together with their properties.
```
  Measurement:
      - experimentDay: 
        experimentHour:
        hasHost: 
        BodyMass:
          hasPhenomenon: #Host, Environment or Sample
        SpecificViableCount:
          hasPhenomenon: #Host, Environment or Sample
        VolumetricViableCount:
          hasPhenomenon: #Host, Environment or Sample
        ViableCount:
          hasPhenomenon:
        Measure:
          hasNumericalValue
          hasUnit:         
        Sample:
          result: 
          resultDate:
          hasType: 
        Pathogen:
          family:
          name: 
          strain:
        Gene:
          name:
        PathogenResistance:
          result:
        Antibiotic:
          name:
        DiagnosticTest:
          testName:
```

For one `Measurement` if it has quantity related to it, we only need to specify one, so either it is a `BodyMass`, `VolumetricViableCount`, `ViableCount`. 

See the example of the config file with multiple Measurements [example mapping file](../blob/master/data/examples/sample2_mapping.yml).
More examples of mapping files can be seen in folder [examples](../blob/master/data/examples/).


## What to fill in? 
The researcher only needs to fill in the **lowercased** (not capitalized) properties. 
In the example below the colon (`:`) after Sample, specifies that concept is nested. 

```
Sample:
  result: 
  resultDate:
  hasType:
```
Compare it to the JSON version of the example:
```
{
  "Sample": {
    "result": null,
    "resultDate": null,
    "hasType": null
  }
}
```

There should be nothing filled in after `Sample:`. `Sample: id` is invalid config.

The property `experimentDay` repeats for multiple concepts, that are directly related to `Experiment`. By duplicating this property, we know what `Measurement` or `Movement` related to Experiment. On one row we can have multiple measurements, that might have different days, therefore we create multiple Experiments concepts. Specifying the experiment days, allows us to correctly related the concepts to `Experiment`. 

### Values options 

The values depend on whether the lowercased key is a property or a relation between two concepts. The [schema](https://github.com/UtrechtUniversity/summer-fair/blob/master/docs/ontology/schema.png) of the ontology, [BioPortal link](https://bioportal.bioontology.org/ontologies/INFECTION_TRANS) or [Ontology website](https://utrechtuniversity.github.io/summer-fair/) helps us with that.

#### Properties

If we need to fill in the property we have 2 options:

1. Write the **column header name** as a string after the colon symbol (with space in between). If string includes spaces, we put it in quotes. Example:
```
   Host:
    id: 'Animal ID'
   ```
   Sometimes we can have series of columns, for example, the have multiple sample of swab per row. In that case in the dataset we can represent columns as `swab1`, `swab2`, `swab3`. For these columns we use `.*` notation.
   We match all the column headers to the pattern enclosed in between the beginning (ˆ) and the end ($) of a string signs, corresponding to the regular expression ˆswab\d$. In the mapping file, for example, the result of the sample can be specified as `result: swab.*`.
  
   For example:

```
 - experimentDay: swab.*_date
    experimentHour:
    hasHost: Host
    Sample:
      hasType: 'Swab'
      result: swab.*
    Pathogen:
      name: swab.*_value
```

   **NOTE** If we have swab1 and respective swab1_pathogen, specifying which pathogen we have identified, we always need to have the same number of columns for swab result and pathogen. 

2. Sometimes the data is not present in the dataset, but rather is a metadata. In this case we use the construct `{automatically_set_to: ""}`. You can think about it as if we add one new column, with the same value per each row.
For example, we know that we have conducting the transmission experiment for E.Coli, therefore we do not specify it in the dataset. However, we would like in the ontology to specify that we identified the pathogen E.Coli if the sample is positive.
   ```
   Pathogen:
    name: {'automatically_set_to': 'E.Coli'}
   ```
    Another example, is the property `experimentID`. We require to have this property, therefore the researcher can fill in any ID she/he wants.
    Example:
    ```
      Experiment:
        experimentID: {'automatically_set_to': 'E.Coli experiment 2022'}
    ```
#### Relations

There are classes that have relations to more than one concepts. For those classes we need to specify the Concept name or Individual name they are related to.

1. Concept 


    For example, quantity `SpecificViableCount` can be ralted to either `Host` or `Environment` with `om:hasPhenomenon`. Depending on where from we took the sample, we chose the correct concept to relate to.
    ```
    SpecificViableCount:
      hasPhenomenon: Host
    ```
    
    OR 
    
    ```
    SpecificViableCount:
      hasPhenomenon: Environment
    ```

2. Individual 
    
In the ontology we already have some predefined individuals. For example, measurement unites as `om:gram`, `om:kg`, `om:colonyFormingUnitPerMillilitre` or types of the `Sample` as `Swab`, `AirFilter`, `EnvironmentalSample`.
In that case we specify one of the already defined individuals. The already created Individuals can be checked on the [Ontology website](https://utrechtuniversity.github.io/summer-fair/#namedindividuals)
For example:
```
Sample:
  result: BS
  resultDate:
  hasType: 'EnvironmentalSample'
```

Another example with relating `om:Measure` to its `om:UnitOfMeasure`
```
Measure:
  hasNumericalValue: d.*_count_ESBL
  hasUnit: colonyFormingUnitPerMillilitre
```





