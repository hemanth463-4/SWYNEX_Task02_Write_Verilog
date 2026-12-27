# SWYNEX VLSI Internship – Task 02

## Project Title
Digital Controller using Verilog HDL

## 1. Objective
To implement a small synthesizable digital controller logic module using Verilog HDL and verify its functionality through simulation.

## 2. Tools Used
- EDA Playground
- Icarus Verilog Simulator
- Verilog HDL

## 3. Logic Equation

Y = (~Reset) & Enable & Input_A & Input_B

The output is HIGH only when Reset is LOW and all other inputs are HIGH.

## 4. Project Files
- Input: Original practice data and data dictionary.
- Output: Verilog design source code.
- Testbench: Verilog testbench code.
- Validation: Validation test cases and results.
- Evidence: Simulation screenshots.
- Documentation: Project explanation.

## 5. Verification
The Verilog design was simulated using Icarus Verilog.

All 16 binary input combinations were tested. All 16 valid combinations produced the expected output.

## 6. Validation Cases
1. Normal input case.
2. Missing input case.
3. Out-of-range input case.

Missing and out-of-range inputs are documented as pre-simulation data validation checks.

## 7. Assumptions
- Reset is active HIGH.
- Inputs are binary values (0 or 1).
- The design uses combinational logic.
- No clock input is required.

## 8. Limitations
- The design supports only single-bit binary inputs.
- Missing and out-of-range values must be checked before simulation.
- This is a simulated practice project.

## 9. Conclusion
The digital controller logic was implemented using Verilog HDL and successfully verified through simulation.
