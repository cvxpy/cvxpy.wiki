CVXPY has the following dependencies:
* Python 2.7
* [setuptools](https://pypi.python.org/pypi/setuptools) >= 1.4
* [CVXOPT](http://abel.ee.ucla.edu/cvxopt/) >= 1.1.6
* [ECOS](http://github.com/ifa-ethz/ecos) >= 1.0.3
* [NumPy](http://www.numpy.org/) >= 1.7.1
* [SciPy](http://www.scipy.org/) >= 0.13.2

To test the CVXPY installation, you additionally need
[Nose](http://nose.readthedocs.org).

CVXPY automatically installs [ECOS](http://github.com/ifa-ethz/ecos) and [CVXOPT](http://abel.ee.ucla.edu/cvxopt/). [NumPy](http://www.numpy.org/) and [SciPy](http://www.scipy.org/) will need to be installed manually.

# Mac OS X

# Ubuntu

## Installing `numpy` and `scipy`
If you already have any of `numpy`, `scipy` or `pip` installed, go ahead and skip the corresponding steps. However, be sure that `numpy` and `scipy` were installed using `pip` and not `apt-get`, or you may experience `PYTHONPATH` errors.


1. Install `gfortran` (needed for `scipy`)

        sudo apt-get install gfortran

2. Install `pip`

        sudo apt-get install python-pip

3. Install python packages`numpy` and `scipy`

        sudo pip install numpy scipy

## Installing `cvxpy`
### `pip` install
    sudo pip install cvxpy

### Install from source
1. Clone the CVXPY repository [here](https://github.com/cvxgrp/cvxpy).
2. Navigate to the top-level of the cloned directory and run

        python setup.py install