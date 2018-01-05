# Prerequisites
1. Python 3.5
2. Linux OS (Minerva is tested only on Linux machines)

# Get the code
Clone or download [Minerva](https://github.com/neptune-ml/minerva) code. Type:
```bash
$ cd your/working/directory
$ git clone https://github.com/neptune-ml/minerva.git
```
Note that you must have writing permission in your working directory.

# Setup [virtualenv](https://virtualenv.pypa.io/en/stable/) <a name="virtualenv"></a>
1. Create virtualenv:
```bash
$ cd your/working/directory
$ virtualenv minerva_venv -p python3.5
```
Note that you must have writing permission in your working directory.

2. Activate newly created environment:
```bash
$ source minerva_venv/bin/activate
```
3. Check if your python is in the Minerva environment. Type:
```bash
$ which python
```
You should get answer similar to this:
```bash
./minerva_venv/bin/python`
```

# Install CUDA-dependent packages
Minerva uses both [PyTorch](http://pytorch.org/) and [TensorFlow](https://www.tensorflow.org/). These packages comes in two flavors, that is with GPU acceleration and without it. Note, that it is **highly recommended to train your solution on GPU**.

### Check your CUDA version
*If you already know your CUDA version go straight to [CUDA](#cuda) section*

There are several ways to get this information:
1. Type:
```bash
$ nvcc --version
```
You should get answer similar to this:
```bash
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2016 NVIDIA Corporation
Built on Sun_Sep__4_22:14:01_CDT_2016
Cuda compilation tools, release 8.0, V8.0.44
```
CUDA version is printed at the end of the last line.

2. If previous step didn't work, type:
```bash
$ cat /usr/local/cuda/version.txt
```
You should get answer similar to this:
```bash
CUDA Version 8.0.61
```

3. If previous steps didn't work, CUDA is probably not installed on your computer. If you want to take advantage on it anyway, ask your system administrator for support.

### CUDA  <a name="cuda"></a>
1. install [TensorFlow](https://www.tensorflow.org/)
```bash
$ pip3 install tensorflow-gpu==1.2.0
```
2. install [PyTorch](http://pytorch.org/), by following [PyTorch Get Started](http://pytorch.org/). Make sure that you picked python 3.5 and appropriate CUDA version.

### no CUDA
It this case, you will work on your processor. Also, you may want to consider using [Neptune](https://neptune.ml 'Machine Learning Lab') to train your models.
1. install [TensorFlow](https://www.tensorflow.org/)
```bash
$ pip3 install tensorflow==1.2.0
```
2. install [PyTorch](http://pytorch.org/), by following [PyTorch Get Started](http://pytorch.org/). Make sure that you picked python 3.5 and None CUDA version.

# Install Minerva requirements
While your environment is activated (check [Setup virtualenv](#virtualenv) section), install remaining requirements. Type:
```bash
$ cd path/to/minerva
$ pip3 install -r requirements.txt
```
Note that you may want to start exploring notebooks, especially [Fashion MNIST](https://github.com/neptune-ml/minerva/blob/master/resources/fashion_mnist/problems/hello-fashion_mnist.ipynb), while installation proceeds.
