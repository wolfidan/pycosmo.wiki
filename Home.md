# pycosmo
A python 2.7 library for reading/manipulating/plotting GRIB or NetCDF files from the COSMO NWP model. Pycosmo was developped
on linux and tested with linux only. As such it is expected NOT to work on windows without significant modifications

# Installation

## Easy way

The easy way is to install either [Anaconda](https://repo.continuum.io/archive/Anaconda2-4.4.0-Linux-x86_64.sh) or [Miniconda](https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh) for Python 2.7. You will then need to install PyNIO with

```
conda install -c conda-forge pynio
conda install icu=58. --channel conda-forge
```

Where the second command fixes some dependency issues. You will also need to install the _pyproj_ library separately

```
conda install pyproj
```
In order to be able to read COSMO files, the pynio library needs to know where the corresponding grib tables are located. Hence you need to set the environment variable NCL_GRIB_PTABLE_PATH to point to the appropriate folder. The necessary grib tables are located in the pycosmo folder under *cosmo_grib_tables*. I would suggest to add the following line to your profile (*~/.profile*) file:

```
export NCL_GRIB_PTABLE_PATH=/data/pycosmo/pycosmo/cosmo_grib_tables/
```
That's it you should be ready to go!
## Hard way

The hard way is to manually install all dependencies and not to use Anaconda. This is very complicated and not recommended...

### External dependencies
You need to have at least a working installation of the swig, netCDF, geos and grib2 libraries 

You can install them by running
```
sudo apt-get install libnetcdf-dev libnetcdf libgrib-api-dev swig libgeos-dev
```
### Python dependencies
The pycosmo library relies on numpy, scipy, matplotlib, pyproj, pynio and (optional) basemap

You can install  numpy, scipy, matplotlib and pyproj by simply running
```
sudo apt-get install python-pip
sudo pip install numpy scipy matplotlib pyproj
```
#### Pynio
For pynio (IO of GRIB files) you need to download the source from

https://www.earthsystemgrid.org/dataset/pynio.1.4.1.0.html

Then unzip the archive and compile the library with
```
export F2CLIBS=name_of_your_fortran_compiler; export F2CLIBS_PREFIX=path_to_your_libfortran_so_files; CFLAGS='-Wno-error=format-security'; sudo -E python setup.py install
```
PyNIO needs some environment variables to be defined to work properly. NCL_GRIB_PTABLE_PATH indicates the path of the grib keys required by Pynio to properly read COSMO files.
These keys can be downloaded from http://www.ncl.ucar.edu/Applications/Files/gt.tar and are also given in your pycosmo folder (folder cosmo_grib_keys). So you need to add the following line in your .bashrc file (or .profile file if you use the spyder IDE, which for some reason does not user .bashrc)
```
export NCL_GRIB_PTABLE_PATH=path_to_your_grib_keys_folder
```
As an example on my computer I run the following command:
```
export F2CLIBS=gfortran; export F2CLIBS_PREFIX=/usr/local/lib/; export CFLAGS='-Wno-error=format-security'; sudo -E python setup.py install
```
And in .profile I add
```
export NCL_GRIB_PTABLE_PATH=~/pycosmo/pycosmo/cosmo_grib_keys/
 ```

#### Basemap (optional)

Basemap allows to plot georeferenced data on maps. It is optional, if you want to install it you need to download it from

https://sourceforge.net/projects/matplotlib/files/matplotlib-toolkits/

Then unzip the archive and start by compiling its dependency geos, go to the geos-3.3.3 folder inside the basemap main folder and run
```
./configure --prefix==/usr/local/
make
sudo make install
```
Then return to the main basemap folder and install the library with
```
sudo python setup.py install
```
### Compilation

Download tar from github, unzip and run the setup.py file
```
git clone https://github.com/wolfidan/pycosmo.git
cd pycosmo
sudo python setup.py install
```
# Usage
Check the examples folder for examples of use