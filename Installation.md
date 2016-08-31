#Installation

First we must ensure that all [prerequisites]() are met. Once all of them are correctly installed and configured it is now possible to start the installation procedure.

First we must clone the github repository into the /opt directory:

```bash
$ cd /opt
$ git clone https://github.com/dice-project/DICE-Anomaly-Detection-Tool.git
```

The next step is to install all required python modules using pip:

```bash
$ sudo pip install -r requirements.txt
```

Once this is complete ADT should be operational.

##Note

It is recommended to run ADT in a virtual environment ([virtualenv](https://virtualenv.pypa.io/en/stable/)).

Installing virtualenv:

```bash 
$ pip install virtualenv
```

Next we have to setup the virtualenv:

```bash
$ cd /opt/_<ADT_DIR>_
$ virtualenv _<ENV_NAME>_
```

In order to enter the newly created virualenv:

```bash
$ source _<ENV_NAME>_/bin/activate
```

Then install the python modules as before:

```bash
$ sudo pip install -r requirements.txt
```