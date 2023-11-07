
## Reaction List File Format
- **Comments**: Lines start with `%`.
- **End Keyword**: `END` or nothing.
- **Reaction**: `A + B -> C + D`.
- **Kinetic Rate**: `KINETIC [keyword] C1 C2 ... Cn`.

## Kinetic Rate Keywords

The ratio is optional and by default is 1.
- **ARR** for Arrhenius Law: `KINETIC ARR C1 C2 C3 ratio`.
- **FALLOFF** for Fall-off Reactions: `KINETIC FALLOFF C1 C2 ... C10 ratio`.
- **PHOT** for Photolysis read from a file:`KINETIC PHOT C1 ratio`.
- **PHOTOLYSIS** for In-list Photolysis: `KINETIC PHOTOLYSIS C1 C2 ... Cn_tab ratio`.
- **EXTRA** for Specific Reactions: `KINETIC EXTRA C1 C2 ... Cn`.
  - MCM Kinetic Rates
    - **Photolysis**: `KINETIC EXTRA 91 C1 C2 C3 ratio`.
    - **Simple Coefficients**: `KINETIC 92 C1 ratio`.
    - **Complex Coefficients**: `KINETIC 93 C1 ratio`.
  - GECKO-A Kinetic Rates
    - **GECKO EXTRA** with labels `100`, `500`, `501`, `502`, `550`: `KINEITC [label] C1 C2 ... Cn ratio` 
    - **Isomerization**: `KINETIC EXTRA 200 C1 C2 C3 C4 C5 ratio`.
- **TB** for Third-Body/RO2-RO2 Reactions: `KINETIC TB [name] [another_keyword] C1 C2 ... Cn ratio`.