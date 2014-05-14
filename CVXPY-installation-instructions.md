# Mac OS X

1. Install the Command Line Tools for Xcode

   Download from the [Apple developer site](http://developer.apple.com/downloads).

2. Install [Anaconda](https://store.continuum.io/cshop/anaconda/)

   Follow the instructions on the [website](https://store.continuum.io/cshop/anaconda/).

3. Install `numpy` and `scipy` using conda from the command-line

        conda install numpy scipy

4. Install `cvxpy` with `pip` from the command-line

        pip install cvxpy

# Ubuntu

1. Install `ATLAS` and `gfortran` (needed for `scs`)

        sudo apt-get install libatlas-base-dev gfortran

2. Install `pip`

        sudo apt-get install python-pip

3. Install Python packages `numpy` and `scipy`

        sudo apt-get install python-numpy python-scipy

4. Install `cvxpy`

        sudo pip install cvxpy

# Debian
As of 2014-05-14 the debian wheezy repositories do **not** meet the minimum cvxpy requirements. If on jessie or sid, the installation is the same as above.

# Windows

## 64 bit

1. Install Python(x,y) - This will take care of just about ALL the standard dependencies, painlessly. I personally uninstalled my python 2.7 releases that existed beforehand, removed the directory (by renaming it) to get rid of any libs, removed any other python versions from the PATH environment variable, and then installed Python(x,y).

2. Install ECOS (requires the steps I outlined in ifa-ethz/ecos#53)

3. Install cvxpy.

## 32 bit

1. Install the 32bit version of Anaconda: https://store.continuum.io/cshop/anaconda/ 
2. Install cvxopt using: https://code.google.com/p/pythonxy/downloads/list?can=2&q=cvxopt (This is a 32bit version)
3. Add "C:\Anaconda\MinGW\bin" to your path
4. Install ecos: pip install ecos
5. Install cvxpy: pip install cvxpy

# Install from source
CVXPY has the following dependencies:
* Python 2.7
* [setuptools](https://pypi.python.org/pypi/setuptools) >= 1.4
* [toolz](http://github.com/pytoolz/toolz/)
* [CVXOPT][1] >= 1.1.6
* [ECOS][2] >= 1.0.3
* [SCS][3] >= 1.0.1
* [NumPy][4] >= 1.7.1
* [SciPy][5] >= 0.13.2

To test the CVXPY installation, you additionally need
[Nose](http://nose.readthedocs.org).

CVXPY automatically installs [ECOS][2], [CVXOPT][1], [SCS][3], and [toolz](http://github.com/pytoolz/toolz/). [NumPy][4] and [SciPy][5] will need to be installed manually. Once you've installed [NumPy][4] and [SciPy][5], installing CVXPY from source is simple:

1. Clone the CVXPY repository [here](https://github.com/cvxgrp/cvxpy).
2. Navigate to the top-level of the cloned directory and run

        python setup.py install

[1]: http://abel.ee.ucla.edu/cvxopt/
[2]: http://github.com/ifa-ethz/ecos
[3]: http://github.com/cvxgrp/scs
[4]: http://www.numpy.org/
[5]: http://www.scipy.org/