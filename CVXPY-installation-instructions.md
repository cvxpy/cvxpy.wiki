# Debian
As of 2014-05-14 the debian wheezy repositories do **not** meet the minimum cvxpy requirements. If on jessie or sid, the installation is the same as above.

# Windows

## 64 bit

1. Install Python(x,y) - This will take care of just about ALL the standard dependencies, painlessly. I personally uninstalled my python 2.7 releases that existed beforehand, removed the directory (by renaming it) to get rid of any libs, removed any other python versions from the PATH environment variable, and then installed Python(x,y).

2. Install ECOS (requires the steps outlined in https://github.com/ifa-ethz/ecos/issues/53)
```
pip install ecos
```

3. Install cvxpy.
```
pip install cvxpy
```
## 32 bit

1. Install the 32bit version of Anaconda: https://store.continuum.io/cshop/anaconda/ 
2. Install cvxopt using: https://code.google.com/p/pythonxy/downloads/list?can=2&q=cvxopt (This is a 32bit version)
3. Add "C:\Anaconda\MinGW\bin" to your path
4. Install ecos with pip.
```
pip install ecos
```
5. Install cvxpy with pip.
```
pip install cvxpy
```