# 1. Installation
After downloading GENOA, you need to install certain requirements to make it run. You can use conda/apt on a linux system. You can also try other installation tools. As GENOA is coupled with the aerosol module SSH-aerosol, all the requirements for SSH-aerosol is also needed to be appropriately installed.

## 1.1 Requirements
* Python 3.x
* Python libraries: numpy, openbabel
* SSH-aerosol v1.3 or later: SSH-aerosol requires the installations of SCONs, blitz, netcdf-c, netcdf-fortran, g++, gfortran compilers, and etc.

## 1.2 Installation with conda

(Last tested 2023/10/15)

### 1. Build a new environment
> `conda env list` # check all current environment

> `conda create -n my_env python=3.8` # build a new conda environment named "my_env"

> `conda activate my_env` # active "my_env"

### 2. Install packages required by **GENOA**
> `conda install -c conda-forge openbabel` # python-openbabel
> > please test its installation in python: `from openbabel import pybel`

### 3. Install packages required by **SSH-aerosol**

Refer to it's [manual](https://cerea.enpc.fr/ssh-aerosol/user_manual.pdf) for more details. If you have had SSH-aerosol installed, please jump steps 3 and 4.
> Download [SSH-aerosol](https://sshaerosol.wordpress.com/)

> Construction tool: Scons
> > `conda install -c anaconda scons` # SCONs

> Compilers: check if it is already installed in the system before its installation.
> > `conda install -c conda-forge cxx-compiler` # c++
> > > `conda install -c conda-forge openmp` # omp.h

> > `conda install -c conda-forge gxx_impl_linux-64` # g++
 
> > `conda install -c conda-forge libgfortran-ng` # gfortran

> > `conda install -c conda-forge libgcc-ng` # gcc

> NetCdf libraies
> > `conda install -c conda-forge libnetcdf` # c++

> > `conda install -c conda-forge netcdf-fortran` # fortran

### 4. Setup path and test SSH-aerosol.

Before going to the next step, please follow steps to check if everything has been installed and be given the good paths for SSH-aerosol.
> `export PATH:` # add to your ./~bashrc file if needed 

> Run a test case
> > `./compile` # compile SSH-aerosol

> > > `./ssh-aerosol INIT/namelist_cond.ssh` # try to run ssh-aerosol with one of the testing cases. Refer to directly contact SSH-aerosol help team if any problems showed up in this step.

# 2. Run the model
Let us try to run the GENOA mode with a simple test case located in the folder: `examples/TOL`. All operations can be done with modifications in the configuration file. Refer page for more details.
> `cd genoa-master/src` # go to the _src_ folder 
> `python3 GENOA.py [your_configuration_file]` # run the GENOA model

## 2.1 Convert a mechanism from different formats (i.e., MCM, GECKO-A, KPP, SSH-aerosol) to the SSH-aerosol format. See page for more details.
> python3 GENOA.py examples/config_MCMtoSSH.ini # convert MCM to SSH-aerosol

> python3 GENOA.py examples/config_GECKOtoSSH.ini # convert a mechanism from the GECKO-A format to the SSH-aerosol format

## 2.2 Run a mechanism with the SSH-aerosol model
> python3 GENOA.py 
 