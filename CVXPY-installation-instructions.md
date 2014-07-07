# Debian
As of 2014-05-14 the debian wheezy repositories do **not** meet the minimum cvxpy requirements. If on jessie or sid, the installation is the same as above.

# Windows

## 64 bit

Here is a step-by-step guide to installing cvxpy on a Windows machine. Reply to this thread with error messages, etc. if you have an issue.
 
(1) If you have Python installed already, it's probably a good idea to remove it first. (Sorry!)
(2) Download the latest version of Python(x,y).
(3) Install Python(x,y). When prompted to select optional components, make sure to check cvxopt and MinGW, as shown below.
 

 

 
(4) We need to set the default compiler as mingw32. Open Notepad and type the following, save the file at C:\Python27\Lib\distutils\distutils.cfg. (This is the default location. If you installed Python somewhere else, use the appropriate location.)
 

 
(5) Open Python(x,y) and launch the interactive console (highlighted button in the picture). This will bring up a console.
 

 
(6) From the console, run "pip install ecos" to install ecos.
(7) We need to install BLAS and LAPACK libraries, and make the scs package use them. Go here to download the win32 version of the dll and lib files of both BLAS and LAPACK. Put them under some directory, say C:\blaslapack, as shown below.
 

 
(8) The system needs to know where to find the libraries. Right click on This PC (or My Computer), click Properties, Advanced system settings, then Environment Variables. Under the System variables list, find a variable named Path, and press Edit. Then, at the end of the list, put the address to the directory where you put the library files. All paths must be separated by semicolons.
 

 
(9) Go here and download the scs package as a zip file. Unzip it.
(10) Browse to scs-master directory, and edit line 48 of the file scs.mk to "USE_LAPACK = 1". Without this, scs won't be able to solve SDPs.
 

 
(11) Browse to the src directory, and open the file cones.c. Edit lines 11 and 13 to look like the following.
 

 
(12) We have to change the numpy settings so that it knows where to find the libraries. Open C:\Python27\Lib\site-packages\numpy\distutils\site.cfg and add the following lines to the end of the file:
 
[blas]
library_dirs = C:\blaslapack
blas_libs = blas
[lapack]
library_dirs = C:\blaslapack
lapack_libs = lapack
 
You can remove what's already in there, and replace the file with just the six lines above.
 

 
(13) Go back to the Python(x,y) terminal, and browse to the python directory of scs-master. From there, type "python setup.py build" to build scs. (If this step results in some error, remove the build directory and try again.) After the build is successful, run "python setup.py install" to install.
(14) After scs is installed, run "pip install cvxpy" to install cvxpy.
(15) Reboot your computer so that the path environment variable we set in step (8) takes effect.
(16) cvxpy should work now. You can use the Spyder IDE from the Python(x,y) home window. Click on the Spyder button to launch it. This IDE allows you to code, run, and view the console all in the same window. In order to check if the installation was successful, open a terminal, browse to C:\Python27\Lib\site-packages\cvxpy, and run "nosetests tests". This runs all unit tests and reports any error found.
 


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