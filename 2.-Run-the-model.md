# 1. Basic commands
> `cd genoa-master/src` # go to the _src_ folder

> `python3 GENOA.py [your_configuration_file]` # run the GENOA model. Refer page for configuration flags and meanings.


***
# 2. What can GENOA do?

Let us try to run the GENOA mode with a simple test case located in the folder: `examples/TOL`. All operations can be done with modifications in the configuration file. Refer page for more details. Please read the configuration files for different operations for more details.


## 1. Mechanism Transfer

Convert a mechanism from different formats (i.e., MCM, GECKO-A, KPP, SSH-aerosol) to the SSH-aerosol format. See page for more details.

> `python3 GENOA.py examples/config_MCMtoSSH.ini` # convert MCM to SSH-aerosol

> `python3 GENOA.py examples/config_GECKOtoSSH.ini` # convert a mechanism from the GECKO-A format to the SSH-aerosol format

## 2. Run Aerosol Model

Run a mechanism with the SSH-aerosol model.

> python3 GENOA.py

## 3. Mechanism reduction

Run a reduction
 