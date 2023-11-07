This guide provides instructions for creating a reaction file compatible with the new GENOA version of SSH-aerosol.

### Namelist Configuration

The reaction file must be specified in the namelist along with the gas-phase species list under the `gas_phase_species` section:

```
&gas_phase_species
species_list_file = "toSSH/C06T/C06T.species",
reaction_list_file = "toSSH/C06T/C06T.reactions",
```
Unlike previous versions, the species list **does not** require a fixed order of species or a count of the species to be declared. To add your species, refrain from including species information in the **first four lines**, as these are reserved for comments and will not be processed.


### Reaction List File Format

- **Comments**: Lines beginning with `%` are treated as comments and ignored. Ensure the first character of a comment line is `%`.
- **Termination**: The keyword 'END' signals the end of the reaction list. If `END` is not present, the file will be read until the end.
- **Reaction Format**: Each reaction must contain at least **two** lines:
  - The **first** line details **reactants** and **products** using the format `A + B -> C + D`. Separate species with `  +  ` and distinguish reactants from products with `  ->  `. All species need to be provided in the species list with their molar weight in g/mol.
  - The **second** line details the kinetic rate using the format `KINETIC [keyword] C1 C2 ... Cn`. Supported keywords include `ARR`, `TB`, `PHOT`, `PHOTOLYSIS`, `EXTRA`, and `FALLOFF`, accommodating various atmospheric chemical kinetics such as those in MCM and GECKO-A mechanisms.

### Kinetic Rate Keywords and Examples
- **ARR**: Arrhenius's Law

   Use the format `KINETIC ARR C1 C2 C3` or `KINETIC ARR C1 C2 C3 C4`. C4 is the lumping ratio used in the reduction, defaults to **1** if not specified. The coefficient count is 3 or 4 if a lumping ratio is provided.

   Examples: 
   ```
   % From GECKO-A
   O3P + NO2 -> NO
   % O3P + NO2 => NO  5.100E-12  0.0   -210.
   KINETIC ARR 5.100E-12 0.0 -210.

   C06000 + NO3 -> 206001 + HNO3
   % C06000 + NO3 => 206001 + HNO3 5.446E-17  0.0 0.
   KINETIC ARR 5.446E-17 0.0 0.0 1.0
   ```

- **FALLOFF**: Fall-off Reactions

  Use the format `KINETIC FALLOFF C1 C2 ... C11`, with n=11 coefficients for GECKO-A fall-off reactions.

   Examples:
   ```
   % From GECKO-A
   3K2000 + NO2 -> P02000
   %G3K2000 + GNO2 + FALLOFF => GP02000 1.125E-11 -1.1 0.
   %  FALLOFF /3.280E-28 -6.9     0.    0.3    0.0    0.0    0.0 /
   KINETIC FALLOFF 1.125E-11 -1.1 0. 3.280E-28 -6.9 0. 0.3 0.0 0.0 0.0 1.0
   ```

- **PHOT** and **PHOTOLYSIS**: Photolysis Reactions

   1. Use `PHOT` to reference tabulation from a separate file: `KINETIC PHOT C1 C2`. C1 is the photolysis index used to track tabulation from the file, C2 is the lumping ratio. The photolysis file  must be specified in the namelist under the `physic_gas_chemistry` section:
   ```
   photolysis_file = 'genoa-test/sophie0404_julia_cmv.phot',
   ```
   Other settings regard to photolysis read from this section is not used currently. 
   
   2. Use `PHOTOLYSIS` to include the tabulation directly within the reaction list: `KINEITC PHOTOLYSIS C1 C2 ... Cn+1`. n is the number of solar zenth angle. Cn+1 is the lumping ratio.

   The number of tabulation and corresponding solar zenth angles (nsza and szas) is specified as a parameter in SSH-aerosol. If needed, please check or modify in the file: `src/include/Module/ModuleInitilisation.f90`:
    ```
     nsza = 11 ! number of solar zenith angles
     szas(11) = (/0d0,1d1,2d1,3d1,4d1,5d1,6d1,7d1,7.8d1,8.6d1,9d1/)
    ```

   Examples:
   ```
   % From GECKO-A
   O3 -> O1D
   %GO3 + HV => GO1D 1.000E+00  0.0      0.
   %  HV /     2  1.00 /
   KINETIC PHOT 2 1.00

   % From CB05
   % NO2 -> NO + O
   KINETIC PHOTOLYSIS  0.931026E-02  0.921901E-02  0.890995E-02  0.837928E-02  0.760031E-02  0.652988E-02  0.510803E-02  0.329332E-02  0.174121E-02  0.511393E-03  0.163208E-03
   ```

- **TB**: Third-Body Reactions

  Use the format `KINETIC TB [name] [another_keyword] C1 C2 ...`. Here, `[name]` can be either `M`, `O2`, `H2O`, `N2`, `H2`, or `RO2`.

  One reaction has to have two keywords if the 1st keyword is `TB`, meaning the kinetic rate computed by the second keyword is multiplied by a concentration specified by '[name]'.

   Examples:
   ```
   3K2000 -> CH3O2 + CO2
   %G3K2000 + PERO1 => GCH3O2  + GCO2 2.000E-12  0.0   -508.
   KINETIC TB RO2 ARR 2.000E-12 0.0 -508.

   O1D -> O3P
   %GO1D + TBODY => GO3P 1.677E-11  0.0   -110.
   KINETIC TB M ARR 1.677E-11 0.0 -110.
   ```
