### Build Tools

`sudo apt-get -q -y install dpkg-dev libc6-dev gcc g++ gfortran make check`

You can also check the `build-essential` meta-package which manages a similar list.

### Linear Algebra Libraries

There are various scenarios where these libraries need to be explicitly installed. Such scenarios include:

1. Python packages, such as numpy and scipy, installed in virtual environments
2. Frameworks like MXNet that make their own packages
3. Java packages that utilize JNI for backend computations

We have the following options:

* BLAS

BLAS is for Basic Linear Algebra Subroutines. LAPACK is for Linear Algebra Package. The packages `libblas3` and `liblapack3` are the Fortran reference implementations from netlib. The dev packages are included in the list for building other packages.

`sudo apt-get -t jessie-backports install libblas3 libblas-dev liblapack3 liblapack-dev`

* ATLAS

"Currently ATLAS supplies optimized versions for the complete set of linear algebra kernels known as the Basic Linear Algebra Subroutines (BLAS), and a subset of the linear algebra routines in the LAPACK library."

`sudo apt-get -t jessie-backports install libatlas3-base libatlas-base-dev liblapack3 liblapack-dev`

* Open BLAS

`sudo apt-get install libopenblas-base libopenblas-dev`

* Others

MKL

#### Choose which linear algebra library to use

`sudo update-alternatives --config libblas.so.3`

`sudo update-alternatives --config liblapack.so.3`

### MXNet

### Python

### NVidia

### TensorFlow