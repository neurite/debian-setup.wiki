Set up Debian for scientific computing, machine learning, deep learning.

## Build Tools

As the name suggests these are for building packages. They are needed by Python and MXNet.

```bash
sudo apt-get install dpkg-dev libc6-dev gcc g++ gfortran make check
```
Note these packages are covered by [the root-bootstrap.sh script](https://github.com/neurite/debian-setup/blob/master/root-bootstrap.sh).

You can also check the [`build-essential`](https://packages.debian.org/stretch/build-essential) meta-package which manages a similar list.

## Linear Algebra Libraries

There are various scenarios where these libraries need to be explicitly installed. Such scenarios include:

1. Python packages, such as numpy and scipy, installed in virtual environments
2. Frameworks like MXNet that make their own packages
3. Java packages that utilize JNI for backend computations

In Debian, we have the following options for linear algebra packages:

* [BLAS](https://packages.debian.org/jessie-backports/libblas3) and [LAPACK](https://packages.debian.org/jessie-backports/liblapack3)

BLAS is for Basic Linear Algebra Subroutines. LAPACK is for Linear Algebra Package. The packages `libblas3` and `liblapack3` are the Fortran reference implementations from [netlib](http://www.netlib.org/).

The dev packages are included in the list for building other packages.

```bash
sudo apt-get -t jessie-backports install libblas3 libblas-dev liblapack3 liblapack-dev
```

* [ATLAS](https://packages.debian.org/jessie-backports/libatlas3-base) (recommended)

"Currently ATLAS supplies optimized versions for the complete set of linear algebra kernels known as the Basic Linear Algebra Subroutines (BLAS), and a subset of the linear algebra routines in the LAPACK library."

```bash
sudo apt-get -t jessie-backports install libatlas3-base libatlas-base-dev
```

* [OpenBLAS](https://packages.debian.org/jessie-backports/libopenblas-base) (recommended)

Another optimized BLAS library. "Unlike Atlas, OpenBLAS provides a multiple architecture library. All kernel will be included in the library and dynamically switched to the best architecture at run time (only on x86 arches)." This package includes implementation of LAPACK.

```bash
sudo apt-get -t jessie-backports install libopenblas-base libopenblas-dev
```

* Others

    * [MKL](https://software.intel.com/en-us/mkl) is Math Kernel Library optimized for Intel. Download from Intel.
    * ACML AMD Core Math Library.
    * [Accelerate](https://developer.apple.com/documentation/accelerate) which includes Apple's implementation of BLAS. It's a standard framework of OS X.

Recommend either ATLAS or OpenBLAS. If you have multiple installs, you can choose which linear algebra library to use by `update-alternatives`,

```bash
sudo update-alternatives --config libblas.so.3
sudo update-alternatives --config liblapack.so.3
```

Finally see a similar summary on [Debian's Wiki of linear algebra libraries](https://wiki.debian.org/DebianScience/LinearAlgebraLibraries).

## Python Packages

Install and run Python via miniconda. See [the note](https://github.com/neurite/debian-setup/wiki/Python) on installing miniconda. Alternatively, anaconda bundles in more packages. I prefer miniconda and handpick packages for individual conda environment.

IDE

* jupyter -- Browser-based IDE

Data I/O

* sqlite -- Database, data I/O
* requests -- HTTP client, data I/O
* pandas -- Data I/O, data munging
* h5py -- HDF5

Scientific computing

* numpy -- "The fundamental package for scientific computing"
* scipy -- "The core package for scientific computing"

Visualization

* matplotlib -- Data plotting
* seaborn -- Statistical data visualization
* bokeh -- Interactive visualization

Machine learning

* scikit-learn -- Machine learning
* scikit-image -- Image processing

Natural language processing

* nltk
* gensim
* spacy

Web scraping

* scrapy
* beautifulsoup

All the packages above can be installed via `conda install <package-name>`.

It's worth noting the SciPy Stack which is now obsolete. But even today a typical Python ML/DL environment includes jupyter, numpy, scipy, pandas, matplotlib, seaborn. Other packages such as scikit-learn, or tensorflow, or mxnet, are added on top of them.

## Numpy

When numpy is installed, it is build against (or linked with) system's linear algebra packages. Numpy by default will build against Atlas if it is installed.

For details, see [site.cfg](https://github.com/numpy/numpy/blob/master/site.cfg.example)

To display which linear algebra package numpy uses, run

```python
import numpy as np
np.show_config()
```

Also see [system_info.py](https://github.com/numpy/numpy/blob/master/numpy/distutils/system_info.py).

If numpy installed by conda, it likely uses MKL. See [conda's documentation on MKL optimization](https://docs.continuum.io/mkl-optimizations/). Results of `np.show_config()` on my laptop,

```
blas_mkl_info:
    libraries = ['mkl_intel_lp64', 'mkl_intel_thread', 'mkl_core', 'iomp5', 'pthread']
    library_dirs = ['/Users/neurite/Applications/miniconda3/envs/temp/lib']
    define_macros = [('SCIPY_MKL_H', None), ('HAVE_CBLAS', None)]
    include_dirs = ['/Users/neurite/Applications/miniconda3/envs/temp/include']
blas_opt_info:
    libraries = ['mkl_intel_lp64', 'mkl_intel_thread', 'mkl_core', 'iomp5', 'pthread']
    library_dirs = ['/Users/neurite/Applications/miniconda3/envs/temp/lib']
    define_macros = [('SCIPY_MKL_H', None), ('HAVE_CBLAS', None)]
    include_dirs = ['/Users/neurite/Applications/miniconda3/envs/temp/include']
lapack_mkl_info:
    libraries = ['mkl_intel_lp64', 'mkl_intel_thread', 'mkl_core', 'iomp5', 'pthread']
    library_dirs = ['/Users/neurite/Applications/miniconda3/envs/temp/lib']
    define_macros = [('SCIPY_MKL_H', None), ('HAVE_CBLAS', None)]
    include_dirs = ['/Users/neurite/Applications/miniconda3/envs/temp/include']
lapack_opt_info:
    libraries = ['mkl_intel_lp64', 'mkl_intel_thread', 'mkl_core', 'iomp5', 'pthread']
    library_dirs = ['/Users/neurite/Applications/miniconda3/envs/temp/lib']
    define_macros = [('SCIPY_MKL_H', None), ('HAVE_CBLAS', None)]
    include_dirs = ['/Users/neurite/Applications/miniconda3/envs/temp/include']
```

## Deep Learning Frameworks

### TensorFlow

CPU package: `tensorflow`. GPU package: `tensorflow-gpu`. The GPU package will be covered in the NVidia section.

#### Option 1

    conda install tensorflow

This installs tensorflow from the default channel. Note for some OS conda installs older versions of tensorflow. For example, as this is being written, conda installs tensorflow version 1.1.0 for osx-64 whereas the current stable version of tensorflow is 1.3.0. The older version of tensorflow also downgrades its dependencies such as numpy and mkl. For linux-64, conda installs the latest version of tensorflow though. Again double check the versions of the packages to be installed.

#### Option 2

    conda install -c conda-forge tensorflow

If you need newer versions of tensorflow which are not available from the default channel, you can use the conda-forge channel.

### [PyTorch](https://github.com/pytorch/pytorch)

Developed by Facebook. Good for research use.

### [Caffe2](https://github.com/caffe2/caffe2)

Caffe was developed by BVLC of UC Berkeley. Caffe2 was adopted and developed by Facebook. Good for industrial (production) use.

[Caffe2 model zoo](https://caffe2.ai/docs/zoo.html).

[Gloo](https://github.com/facebookincubator/gloo) for distributed GPU training.

### [MXNet](https://github.com/apache/incubator-mxnet)

Started in UW. Adopted by Apache. This is the default deep learning framework adopted by AWS.

[Example notebooks](https://github.com/dmlc/mxnet-notebooks).

[MXNet model zoo](https://mxnet.incubator.apache.org/model_zoo).

Follow these steps to install MXNet in conda,

1. Create a conda environment `conda create --name mxnet`
2. Activate the conda environment `source activate mxnet`
3. Install numpy via conda `conda install numpy`
4. Install mxnet via pip `pip install mxnet graphviz`

Note, if mxnet is installed using pip *without* installing numpy first using conda, numpy will be pulled in as a dependency of mxnet. On my MacBook, numpy installed via pip is linked against the OS X Accelerate framework. Whereas conda's numpy is linked against a locally installed MKL library. The package graphviz is a dependency on top of mxnet.

### [CNTK](https://github.com/Microsoft/CNTK)

Microsoft deep learning toolkit.

(To be tested:)

(OS prerequisites: openmpi)

(conda install numpy scipy h5py jupyter)

### [Keras](https://github.com/fchollet/keras)

### [DMTK](https://github.com/Microsoft/DMTK)

Microsoft distributed learning toolkit.

### [XGBoost](https://github.com/dmlc/xgboost)

Boosted trees. Well this is not deep learning. But it has been used a lot in competitions.

## NVidia

(To be written)
