# MOC Nozzle Design

MATLAB implementation of the Method of Characteristics (MOC) for designing a minimum length supersonic planar rocket nozzle.

---

## Overview

This project computes the characteristic grid and generates the wall contour for a minimum length supersonic nozzle using classical compressible flow theory.

The implementation is based on:

- Isentropic flow relations  
- Prandtl Meyer expansion theory  
- Method of Characteristics  

---

## Repository Contents

This repository contains the following MATLAB files:

- `MOC.m`  
  Main execution script

- `PM_EQUATION.m`  
  Computes the Prandtl Meyer function

- `A_M_RELATION.m`  
  Solves the Area Mach number relation

All three files must remain in the same directory for proper execution.

---

## Requirements

- MATLAB R2020 or later recommended  
- No additional toolboxes required  

---

## How to Use

1. Download or clone this repository.
2. Ensure the following files are placed in the same folder:
   - `MOC.m`
   - `PM_EQUATION.m`
   - `A_M_RELATION.m`
3. Open MATLAB.
4. Set the current working directory to the folder containing these files.
5. Run the following command in the MATLAB Command Window:

```matlab
MOC
```

The program will compute the characteristic mesh and generate the nozzle contour.

---

## Output

The script generates:

- Characteristic line grid  
- Nozzle wall contour coordinates  
- Flow property distribution across the grid  

---

## Future Improvements

- Axisymmetric nozzle implementation  
- Thrust and performance estimation module  
- GUI interface  
- Optimization capability  
- Integration with AI assisted design support  

---

## License

This project is open source and available for educational and research purposes.
