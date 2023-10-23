This is a step-by-step guide on running the TOLEG reduction case in CEREA clusters. I've tested on agartha, kyoto, and urbino. 

Please note that the reduction results may vary when executed on different systems or if there have been changes to the configuration files. Ensure that your GENOAv2.2 is updated to the latest git version if necessary before running new reductions. [Use branch v2.2](https://gitlab.enpc.fr/cerea/codes/genoa/-/tree/v2.2?ref_type=heads.)

Here is the version of genoa v2.2 I used for this test case:
`/net/libre/agartha/wangz/GENOA_Training/genoa`

All reduction results can also be found in the above directory.

1. **Login to any CEREA Cluster:**
   ```
   ssh –XA agartha # Ubuntu 20.04.4 LTS (GNU/Linux 5.4.0-153-generic x86_64)
   ```

2. **Prepare the SSH-aerosol Model:**
   - Download SSH-aerosol from [gitlab](https://gitlab.enpc.fr/cerea/codes/ssh-aerosol).
   - Clean and compile SSH-aerosol:
     ```
     ./clean -g=fast
     ./compile -g=fast
     rm ssh-aerosol
     ```
   If you encounter difficulties with steps 1 and 2, you can use this ssh-aerosol from my repository: 
   `/net/libre/agartha/wangz/GENOA_Training/ssh-aerosol`

   - Modify the path to SSH-aerosol in config.ini to point to the SSH-aerosol folder you've just compiled:
   ```
   vi ../examples/TOL/config_example_TOL.ini
   ```

3. **Initiate a Reduction:**
   - Verify the configuration file. Check the reduction parameters and options.
   - Execute a reduction:
     ```
     cd /net/libre/agartha/wangz/GENOA_Training/genoa
     mkdir totos/ # a place to save log files
     cd src/
     nohup python3 GENOA.py ../examples/TOL/config_example_TOL.ini > ../totos/totoA &
     ```
   If it's the first run, it will take more time to copy SSH-aerosol models to ../SSH/.

4. **Review Reduction Results:**
   - Print messages: `vi totoA`
   - Reduction information: `vi ../toSSH/CaseRdc_A`
   - Reference & reduced mechanisms: `cd ../toSSH/A_chems/`
   - Simulated SOA concentrations: `cd ../results/A/`

5. **Test the Same Test Case on Other Clusters:**
   - Kyoto (Ubuntu 20.04.4 LTS (GNU/Linux 5.4.0-120-generic x86_64)):
     ```
     nohup python3 GENOA.py ../examples/TOL/config_kyoto.ini > ../totos/totoK &
     ```
   - Carthage (Ubuntu 22.04.2 LTS (GNU/Linux 5.15.0-84-generic x86_64)):
     ```
     nohup python3 GENOA.py ../examples/TOL/config_carthage.ini > ../totos/totoC &
     ```