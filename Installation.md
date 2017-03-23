# Installation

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

## Virtualenv

It is recommended to run ADT in a virtual environment ([virtualenv](https://virtualenv.pypa.io/en/stable/)).

Installing virtualenv:

```bash 
$ pip install virtualenv
```

Next we have to setup the virtualenv:

```bash
$ cd /opt/<ADT_DIR>
$ virtualenv <ENV_NAME>
```

In order to enter the newly created virualenv:

```bash
$ source <ENV_NAME>/bin/activate
```

Then install the python modules as before:

```bash
$ sudo pip install -r requirements.txt
```
# Note

In some instances tensorflow pip based installation might fail. In this case try:

### Ubuntu/Linux 64-bit, CPU only, Python 2.7
```$ export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/linux/cpu/tensorflow-0.12.1-cp27-none-linux_x86_64.whl```

### Ubuntu/Linux 64-bit, GPU enabled, Python 2.7
### Requires CUDA toolkit 8.0 and CuDNN v5.1. For other versions, see "Installing from sources" below.
```$ export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow_gpu-0.12.1-cp27-none-linux_x86_64.whl```

### Mac OS X, CPU only, Python 2.7:
```$ export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/mac/cpu/tensorflow-0.12.1-py2-none-any.whl```

### Mac OS X, GPU enabled, Python 2.7:
```$ export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/mac/gpu/tensorflow_gpu-0.12.1-py2-none-any.whl```

### Ubuntu/Linux 64-bit, CPU only, Python 3.4
```$ export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/linux/cpu/tensorflow-0.12.1-cp34-cp34m-linux_x86_64.whl```

### Ubuntu/Linux 64-bit, GPU enabled, Python 3.4
### Requires CUDA toolkit 8.0 and CuDNN v5.1. For other versions, see "Installing from sources" below.
```$ export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow_gpu-0.12.1-cp34-cp34m-linux_x86_64.whl```

### Ubuntu/Linux 64-bit, CPU only, Python 3.5
```$ export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/linux/cpu/tensorflow-0.12.1-cp35-cp35m-linux_x86_64.whl```

### Ubuntu/Linux 64-bit, GPU enabled, Python 3.5
### Requires CUDA toolkit 8.0 and CuDNN v5.1. For other versions, see "Installing from sources" below.
```$ export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow_gpu-0.12.1-cp35-cp35m-linux_x86_64.whl```

### Mac OS X, CPU only, Python 3.4 or 3.5:
```$ export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/mac/cpu/tensorflow-0.12.1-py3-none-any.whl```

### Mac OS X, GPU enabled, Python 3.4 or 3.5:
```$ export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/mac/gpu/tensorflow_gpu-0.12.1-py3-none-any.whl```