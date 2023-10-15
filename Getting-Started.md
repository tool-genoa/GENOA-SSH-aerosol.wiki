# 1. Installation
After downloading GENOA, you need to install certain requirements to make it run. You can use conda/apt on a linux system. You can also try other installation tools. As GENOA is coupled with the aerosol module SSH-aerosol, all the requirements for SSH-aerosol is also needed to be appropriately installed.

## 1.1 Requirements
* Python 3.x
* Python libraries: numpy, openbabel
* SSH-aerosol v1.3 or later: SSH-aerosol requires the installations of SCONs, blitz, netcdf-c, netcdf-fortran, g++, gfortran compilers, and etc.

## 1.2 Installation with conda (Last tested 2023/10/15)
* Build a new environment
> `conda env list` # check all current environment

> `conda create -n my_env python=3.8` # build a new conda environment named "my_env"

> `conda activate my_env` # active "my_env"

* Install packages required by GENOA
> `conda install -c conda-forge openbabel` # python-openbabel
> > please test its installation in python: `from openbabel import pybel`

* Install packages required by SSH-aerosol
> construction tool
> > `conda install -c anaconda scons` # SCONs

> Compilers
> > `conda install -c conda-forge cxx-compiler` # c++

> > > `conda install -c conda-forge openmp` # omp.h

> > `conda install -c conda-forge gxx_impl_linux-64` # g++
 
> > `conda install -c conda-forge libgfortran-ng` # gfortran

> > `conda install -c conda-forge libgcc-ng` # gcc

> NetCdf
> > `conda install -c conda-forge libnetcdf` # c++

> > `conda install -c conda-forge netcdf-fortran` # fortran




## 1.3 Installation with apt

# 2. Run the model

## 2.1 
 