In this tutorial we show how to run estimation algorithm from [algorithm tutorial](SUMMERFAIR-algorithms-tutorial) using [docker-compose.yml](../blob/master/docker-compose.yml) file. 

#### Prerequisites 

To run this tutorial we need to preprocess the dataset and have a mapping file filled in. 
You can check [tutorial](https://github.com/UtrechtUniversity/summer-fair/wiki/SUMMERFAIR-Tutorial#Data-preparation-and-mapping) section Data preparation and mapping.

## Docker-compose file 
Docker-compose allows us to run multiple services. In the docker-compose we run 3 docker images (services): 

1. `triplestore`: image that runs the triplestore 
2. `mapping`: image that maps the data from dataset to the ontology schema, populates it and uploads it to triplestore 
3. `algorithm`: image that runs the estimation algorithm in R and stores the outcome 

In the docker-compose file for each service we specify the `build` parameter, where we specify which Dockerfile or image from Dockerhub to run.

In the docker-compose file we specify the dependencies of the services:

* Service `mapping` runs after the database **mydataset** is created in service `triplestore` (check _healthcheck_). 
* Service `algorithm` runs only after service `mapping` is succesfully executed (populated ontology is uploaded to the triplestore)

### Instructions


1. Start docker

2. Open the terminal at the root folder. Or open the terminal and go to root folder.

3. Place dataset file and mapping file in src/create_ontology/map_ontology/ folder (or any subfolder of this folder)

4. Build  the docker-compose and provide the arguments to the build command with respective filename for dataset and mapping: 

```
$ docker-compose build --build-arg CONFIG= %HERE IS CONFIG% --build-arg FILENAME= %HERE IS FILENAME%

# example of the build command, where config and filenames are stored in data subfolder of map_ontology folder

docker-compose build --build-arg CONFIG=data/result_2.yml --build-arg FILENAME=data/results_exp3_r123_rfile.xlsx 
```
5. Run docker-compose to initialize the containers 

```
$ docker-compose up
```

The containers will be initialized based on dependencies. 

Once the `algorithm` service is executed succesfully you should see the estimation parameters in your console, as well as having the algorithm output file (_algorithmOutput.rds_) stored in `src/R` folder as an R object.

Example of the output of local algorithm: 

```
algorithm_1    | $estimation
algorithm_1    | Coefficients:
algorithm_1    | (Intercept)   treatment1   treatment2  
algorithm_1    |      2.0199      -0.6861      -1.6575  
algorithm_1    | 
algorithm_1    | Degrees of Freedom: 34 Total (i.e. Null);  32 Residual
algorithm_1    | Null Deviance:     117.6 
algorithm_1    | Residual Deviance: 93.71       AIC: 124.9

```