### Build Tools

`sudo apt-get -q -y install dpkg-dev libc6-dev gcc g++ gfortran make check`

### Linear Algebra Libraries

There are various scenarios that require these libraries to be explicitly installed. Such scenarios include:

1. Python packages, such as numpy and scipy, installed in virtual environments
2. Frameworks like MXNet that makes its own packages
3. Java packages that utilize JNI for backend computations

#### BLAS

The dev packages are included for building packages.

`sudo apt-get install libblas3 libblas-dev liblapack3 liblapack-dev`

#### ATLAS

`sudo apt-get install libatlas3-base libatlas-base-dev liblapack3 liblapack-dev`

#### Open BLAS

`sudo apt-get install libopenblas-base libopenblas-dev`

#### Others

MKL

#### Choose which linear algebra library to use

`sudo update-alternatives --config libblas.so.3`

`sudo update-alternatives --config liblapack.so.3`

### MXNet

### Python

### NVidia

### TensorFlow