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



e -> ES endpoint
t -> train
f -> load config file
m -> method
v -> validate
x -> export model
d -> detect anomalies


*NOTE*: This tool is still a work in progress. All commands