In order to run ADP we must execute the following command:

```bash
python dmonadp.py <args>
```

There are currently two ways of configuring ADT. First we have the command line arguments and second we have the configuration file. 

#Command Line arguments

```bash
$ python dmonadp.py -h
```
**h** -> This argument will list a short help message detailing some basic usage of for ADT

```bash
$ python dmonadp.py -f <file_location>
```

**f** -> This argument will ensure that the selected configuration file is loaded.

```bash
$ python dmonadp.py -e <es_endpoint>
```

**e** -> This argument allows the setting for the elasticsearch endpoint. 

**NOTE:** It is important to note that in future versions ADT will be integrated with DMon and will be able to query the
DMon query endpoint not just the elasticsearch one.


```bash
$ python dmonadp.py -a <es_query> -t -m <method_name> -v <folds> -x <model_name>
```
**a** -> This represents the query that is to be issued to elasticsearch. The resulting data will be used for training. 
         The query is a standard elasticsearch [query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl.html) containing also the desired timeframe for the data.

**t** -> This instructs ADT to initiate the training of the  predictive model. 

**m** -> This represents the name of the method used to create the predictive model.

**v** -> This instructs ADT to run cross validation on the selected model for a set of defined _folds_.  

**x** -> This allows the exporting of the predictive model in PMML format.

**NOTE:** The last two arguments, **v** and **x**, are optional. 

```bash
$ python dmonadp.py -a <query> -d <model_name>
```

**d** -> This enables the detection of anomalies using a specified pre-trained predictive model (identified by its name). 
     

#Configuration File

The configuration file allows the definition of all of the arguments already listed. Here is an example:

```
[Connector]
ESEndpoint:85.120.206.27
IndexName:anomalies
Timeout:30
Query:<es_query>

Method:<method_name>
Training:True
Validate:True
Detect: <model_name>
Export: <model_name>

[MethodSettings]

set1:none
set2:none
set3:none
........
```

The _MethodSettings_ section of the configuration files allows the setting of different parameters of the chosen training method. These parameters can't be set using the command line arguments.

**NOTE**: This tool is still a work in progress. All commands and their behaviours are subject to changes. Please consult the repository [changelog](https://github.com/dice-project/DICE-Anomaly-Detection-Tool/wiki/Changelog) to see any significant changes.