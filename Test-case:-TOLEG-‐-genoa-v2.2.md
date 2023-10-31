This is a step-by-step guide on running the TOLEG reduction case in CEREA clusters. I've tested on agartha, kyoto, and carthage. 

**TOLEG** is an example reference mechanism, containing 30 reactions and 20 species (including 9 condensables). It was extracted from Victor's TOL mechanism, where the Psat of the condensables from Victor's TOL scheme was divided by 1000 to have observable SOA production in SSH-aerosol simulations.

Please note that the reduction results may vary when executed on different systems or if there have been changes to the configuration files. Ensure that your **GENOAv2.2 is updated** to the latest GitLab version before running new reductions. [Use branch v2.2](https://gitlab.enpc.fr/cerea/codes/genoa/-/tree/v2.2?ref_type=heads.)

All the related configuration files and reduction results can be found at:
`/net/libre/agartha/wangz/GENOA_Training/genoa`

1. **Login to any CEREA Cluster:**
   ```
   ssh –XA agartha # any cluster should work.
   ```

2. **Prepare the SSH-aerosol Model:**
   - Download SSH-aerosol from [GitLab](https://gitlab.enpc.fr/cerea/codes/ssh-aerosol).
   - Clean and compile SSH-aerosol:
     ```
     ./clean -g=fast
     ./compile -g=fast
     rm ssh-aerosol # important step!
     ```
   If you encounter any issues with the above steps, consider using the ssh-aerosol version from my repository:
     ```
     /net/libre/agartha/wangz/GENOA_Training/ssh-aerosol
     ```

   - Modify the path to SSH-aerosol in `config.ini` to point to the SSH-aerosol folder you've just compiled:
   ```
   vi ../examples/TOL/config_example_TOL.ini
   ```

3. **Run a Reduction:**
   - Review the configuration file to ensure that all reduction parameters and options are set the way you want.
   - Prepare the initial/background conditions for training and testing. Update the path in the configuration file (`[input]/pathInitFiles`) to point to these conditions.
   - Run a reduction:
     ```
     cd /net/libre/agartha/wangz/GENOA_Training/genoa
     mkdir totos/ # An optional directory for log files.
     cd src/
     nohup python3 GENOA.py ../examples/TOL/config_example_TOL.ini > ../totos/totoA &
     ```
     Note: The initial run may be time-consuming due to the copying of SSH-aerosol models to `../SSH/`.

4. **Review Reduction Results:**
   - Rrinted messages: `vi ../totos/totoA`
   - Reduction information: `vi ../toSSH/CaseRdc_A`
   - Reference & reduced mechanisms: `cd ../toSSH/A_chems/`
   - Testing results simulated under different initial conditions (refer to the configuration file): `vi ../toSSH/A_chems/Testing_TOLA-7_all`
   - Simulated SOA concentrations: `cd ../results/A/`

5. **Results Simulate by Different Clusters:**
   - **agartha** (Ubuntu 20.04.4 LTS (GNU/Linux 5.4.0-153-generic x86_64)):
     ```
     nohup python3 GENOA.py ../examples/TOL/config_example_TOL.ini > ../totos/totoA &
     ```

   - **kyoto** (Ubuntu 20.04.4 LTS (GNU/Linux 5.4.0-120-generic x86_64)):
     ```
     nohup python3 GENOA.py ../examples/TOL/config_kyoto.ini > ../totos/totoK &
     ```

   - **carthage** (Ubuntu 22.04.2 LTS (GNU/Linux 5.15.0-84-generic x86_64)):
     ```
     nohup python3 GENOA.py ../examples/TOL/config_carthage.ini > ../totos/totoC &
     ```

     In my tests, all reductions generated a condensed mechanism (12 reactions, 9 gas-phase species, and 5 aerosols) with a testing error of 1.70%.