
## Reaction List File Format
- **Comments**: Lines start with `%`.
- **End Keyword**: `END` or nothing.
- **Reaction**: `A + B -> C + D`.
- **Kinetic Rate**: `KINETIC [keyword] C1 C2 ... Cn`.

## Kinetic Rate Keywords

The ratio is optional and by default is 1.
- **ARR** for Arrhenius law: `KINETIC ARR C1 C2 C3 ratio`.
- **FALLOFF** for Fall-off reactions: `KINETIC FALLOFF C1 C2 ... C10 ratio`).
- **PHOT**: tabulated photolysis read from a file (`KINETIC PHOT C1 ratio`).
- **PHOTOLYSIS**: In-list tabulation (`KINETIC PHOTOLYSIS C1 C2 ... Cn_tab ratio`).
- **EXTRA**: Specific reactions (`KINETIC EXTRA C1 C2 ...`).
  - MCM Kinetic Rates
    - **Photolysis**: `KINETIC EXTRA 91 C1 C2 C3 ratio`.
    - **Simple Coefficients**: `KINETIC 92 C1 ratio`.
    - **Complex Coefficients**: `KINETIC 93 C1 ratio`.
  - GECKO-A Kinetic Rates
    - **GECKO EXTRA** with labels `100`, `500`, `501`, `502`, `550`: 
    - **Isomerization**: `KINETIC EXTRA 200 C1 C2 C3 C4 C5 [C6(optional)]`.

- **TB**: Third-Body/RO2-RO2 reactions (`KINETIC TB [name] [another_keyword] C1 C2 ...`).