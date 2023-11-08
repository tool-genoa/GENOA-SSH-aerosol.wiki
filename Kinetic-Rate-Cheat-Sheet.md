
## Reaction List File Format
- **Comments**: Lines start with `%`.
- **End Keyword**: `END` or nothing.
- **Reaction**: `A + B -> C + D`.
- **Kinetic Rate**: `KINETIC [keyword] C1 C2 ... Cn`.

## Kinetic Rate Keywords

The parameter `ratio` is **optional** and by default is 1.
- **ARR** for Arrhenius Law: `KINETIC ARR C1 C2 C3 ratio`.
- **PHOT** for Photolysis read from a file:`KINETIC PHOT C1 C2`. C2 is the ratio but not optional.
- **PHOTOLYSIS** for In-list Photolysis: `KINETIC PHOTOLYSIS C1 C2 ... Cnsza ratio`.
- **FALLOFF** for Fall-off Reactions: `KINETIC FALLOFF C1 C2 ... C10 ratio`.

- **EXTRA** for Specific Reactions: `KINETIC EXTRA C1 C2 ... Cn ratio`.
  - MCM Kinetic Rates
    - **Photolysis**: `KINETIC EXTRA 91 C1 C2 C3 ratio`.
    - **Simple Coefficients**: `KINETIC 92 C1 ratio`.
    - **Complex Coefficients**: `KINETIC 93 C1 ratio`.
  - GECKO-A Kinetic Rates
    - **GECKO EXTRA** with labels `100`, `500`, `501`, `502`, `550`: `KINEITC [label] C1 C2 ... Cn ratio`. n >= 3 (n_Arrhenius).
    - **Isomerization**: `KINETIC EXTRA 200 C1 C2 ... C8 ratio`.
- **TB** for Third-Body/RO2-RO2 Reactions: `KINETIC TB [name] [another_keyword] C1 C2 ... Cn ratio`.