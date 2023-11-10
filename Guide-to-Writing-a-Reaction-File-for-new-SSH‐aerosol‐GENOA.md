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
- **Reaction Syntax**: Each reaction requires a minimum of **two** lines:
  - The **first** line details **reactants** and **products** using the format `A + B -> C + D`. Separate species with `  +  ` and distinguish reactants from products with `  ->  ` (Ensure there is a **space** before and after the `+` and `->` signs for clarity). All species must be defined in the species list with their molar weights (g/mol).
  - The **second** line details the kinetic rate using the format `KINETIC [keyword] C1 C2 ... Cn`. Supported keywords include `ARR`, `TB`, `PHOT`, `PHOTOLYSIS`, `EXTRA`, and `FALLOFF`, accommodating various atmospheric chemical kinetics such as those in MCM and GECKO-A mechanisms.

### Kinetic Rate Keywords and Examples
- **ARR**: Arrhenius Law

   Use the format `KINETIC ARR C1 C2 C3 C4(optional)`. C4 is the lumping ratio used in the reduction, defaults to **1** if not specified. The coefficient count is 3 or 4 if a lumping ratio is provided.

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

  Use the format `KINETIC FALLOFF C1 C2 ... C11` for GECKO-A fall-off reactions.

   Examples:
   ```
   % From GECKO-A
   3K2000 + NO2 -> P02000
   %G3K2000 + GNO2 + FALLOFF => GP02000 1.125E-11 -1.1 0.
   %  FALLOFF /3.280E-28 -6.9     0.    0.3    0.0    0.0    0.0 /
   KINETIC FALLOFF 1.125E-11 -1.1 0. 3.280E-28 -6.9 0. 0.3 0.0 0.0 0.0 1.0
   ```

- **PHOT** and **PHOTOLYSIS**: Photolysis Reactions

   1. Use `PHOT` to reference tabulation from a separate file: `KINETIC PHOT C1 C2`. C1 is the photolysis label, which correlates to the tabulation in the specified file, and C2 is the lumping ratio (**Not optional!**). The photolysis file must be specified in the namelist under the `physic_gas_chemistry` section:
   ```
   photolysis_file = 'genoa-test/sophie0404_julia_cmv.phot',
   ```
   Please note that other photolysis-related settings in this section are **not** currently used, except for cloud attenuation `attenuation`.

   
   2. Use `PHOTOLYSIS` to include the tabulation directly within the reaction list: `KINEITC PHOTOLYSIS C1 C2 ... Cn Cn+1(optional)`. `n` is the number of solar zenth angle and `Cn+1` is the optional lumping ratio.

    The count of tabulations `nsza` and the corresponding list of solar zenith angles `szas` have been defined as parameters within SSH-aerosol. These can be checked and modified in `src/include/Module/ModuleInitilisation.f90` if necessary:
    ```
     nsza = 11 ! number of solar zenith angles
     szas(11) = (/0d0,1d1,2d1,3d1,4d1,5d1,6d1,7d1,7.8d1,8.6d1,9d1/) ! corresponding list of sza
    ```

   When specifying your photolysis reactions, ensure that the tabulations and coefficients align with the defined solar zenith angles for accurate representation and processing within SSH-aerosol.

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

- **EXTRA**: Specific Reactions

  Use the format `KINETIC EXTRA C1 C2 ... Cn`. The `EXTRA` category contains a variety of specific kinetic rates as used in the MCM, GECKO-A, CB05, RACM2, and other mechanisms.

  `C1` is the initial EXTRA label and can signify:
   - Numbers `100`, `200`, `500`, `501`, `502`, and `550` correspond to GECKO-A kinetic rates, to be explained further.
   - Numbers between `90` and `99` correspond to MCM kinetic rates, to be explained further.
   - Number `10` correspond to kinetic types previously used in SSH-aerosol. A second label `C2` is necessary for specifying the kinetic rate further.

   Additionally, users have the option to define their own kinetic rate types within the `src/include/MODule/ModuleChemkineitc.f90` file and implement them using the respective label. It is important to ensure that any new label introduced does not duplicate those already in use.

- **RO2**: RO2-RO2 Reactions

  Use the format `KINETIC RO2 [iRO2] [another_keyword] C1 C2 ...`. The `iRO2` is the RO2 pool label (a integer from `1` to `nRO2_group`). If there is only one RO2 pool, `[iRO2] `should be 1. If there are **multiple** RO2 pools (e.g., in GECKO-A with 9 RO2 pools), `[iRO2]` can range from 1 to 9.

  When simulations account for RO2-RO2 reactions (`tag_RO2` = 1 with only generated RO2 concentrations or `tag_RO2` = 3 with both background and generated RO2 concentrations), a RO2 species list **must** be provided. This list should include the names of RO2 species and their respective RO2 pool labels. For example:

  ```
  ...
  CH3O2 1
  CH3CH2O2 2
  ...
  ```
  Ensure that the gas-phase species list contains species named `RO2pool[iRO2]` to have RO2 group concentrations in outputs.

  Examples:
  ```
   3K2000 -> CH3O2 + CO2
   %G3K2000 + PERO1 => GCH3O2  + GCO2 2.000E-12  0.0   -508.
   KINETIC RO2 2 ARR 2.000E-12 0.0 -508.
  ```

- **TB**: Third-Body Reactions

  Use the format `KINETIC TB [name] [another_keyword] C1 C2 ...`. The `[name]` should be either `M`, `O2`, `H2O`, `N2`, or `H2`.

  If the first keyword in a reaction is **TB** or **RO2**, the reaction **must include a second keyword**. Its kinetic rate, as determined by this second keyword, will be adjusted by the concentration specified by `[name]`.

   Examples:
   ```
   O1D -> O3P
   %GO1D + TBODY => GO3P 1.677E-11  0.0   -110.
   KINETIC TB M ARR 1.677E-11 0.0 -110.
   ```


### MCM Kinetic Rates in SSH-aerosol
SSH-aerosol now **fully** integrates kinetic rates from the Master Chemical Mechanism [(MCM)](https://mcm.york.ac.uk/MCM/browse). The labels from `90` to `99` for the `EXTRA` kinetic rate type are preserved for MCM reactions.

Updates were made on November 6, 2023, using data from the MCM version 3.3.1: `mcm_3-3-1_unix/mcm_3-3-1_fortran_complete.txt`.

- [Photolysis Rates](https://mcm.york.ac.uk/MCM/rates/photolysis) - with EXTRA label **91**
  
  Use the format `KINEITC EXTRA 91 C1 C2 C3 C4(optional)`. The coefficients `C1` to `C3` represent the `j`, `m`, `n` for calculating the `J` value, with `C4` as an optional lumping ratio.

  Example:
  ```
  % From MCM
  NAPINAOOH -> PINAL
  %J<41>
  KINETIC EXTRA 91 7.649E-06 0.682 0.279

  NAPINAOOH -> PINAL
  %J<41>
  KINETIC EXTRA 91 7.649E-06 0.682 0.279 0.5
  ```

- [Simple Rate Coefficients](https://mcm.york.ac.uk/MCM/rates/generic) - with EXTRA label **92**

  Use the format `KINETIC 92 C1 C2(optional)`. `C1` is the label for generic rate coefficients, with `C2` as an optional lumping ratio. 

  The `C1` label ranges from `1` to `12`, corresponding to MCM generic rate coefficients `KRO2NO`, `KRO2HO2`, `KAPHO2`, `KAPNO`, `KRO2NO3`, `KNO3AL`, `KDEC`, `KROPRIM`, `KROSEC`, `KCH3O2`, `K298CH3O2`, and `K14ISOM1`, respectively.

- [Complex Rate Coefficients](https://mcm.york.ac.uk/MCM/rates/complex) - with EXTRA label **93**

  Use the format `KINETIC 93 C1 C2(optional)`. `C1` is the label for complex rate coefficients, with `C2` as an lumping ratio. 
  
  The `C1` label ranges from `1` to `18`, corresponding to MCM complex rate coefficients `KMT01` to `KMT18`. It also includes additional codes such as `21` for `KFPAN`, `22` for `KBPAN`, `23` for `KBPPN`, and `30` for `KRO2`.


### GECKO-A Kinetic Rates in SSH-aerosol
SSH-aerosol now integrates **most** kinetic rates from the Generator for Explicit Chemistry and Kinetics of Organics in the Atmosphere [(GECKO-A)](https://geckoa.lisa.u-pec.fr) box model. 

- Photolysis Reactions

  Use the format `KINEITC PHOT C1 C2` to read tabulated photolysis from a separate file. Note that SSH-aerosol's current photolysis interpolation may not fully align with the GECKO-A box model.

- Fall-off Reactions

  Use the format `KINEITC FALLOFF C1 C2 ... C11`.

- EXTRA Reactions

  SSH-aerosol has adopted the **same** labels for EXTRA reactions as those used in GECKO-A. `n` ( = 3 ~ 9) for `Cn` is eqal to `n_Arrhenius + n_parameters`.
  - `KINEITC EXTRA 100 C1 C2 C3 C4(optional)`: For third-order reactions such as `O + O2 + M -> O3`.
  - `KINEITC EXTRA 500 C1 C2 C3 C4(optional)`: Reaction with water vapor. 
  - `KINEITC EXTRA 501 C1 C2 ... C6 C7(optional)`: Reaction specific to `HO2 + HO2 -> H2O2`.
  - `KINEITC EXTRA 502 C1 C2 C3 C4(optional)`: Reaction with water dimer.
  - `KINEITC EXTRA 550 C1 C2 ... C9 C10(optional)`: `OH + HNO3` reaction.
  - Other GECKO-A EXTRA labels will be implemented as needed.

- Isomerization Reactions

  Use the format `KINEITC EXTRA 200 C1 C2 ... C8 C9(optional)`. 
