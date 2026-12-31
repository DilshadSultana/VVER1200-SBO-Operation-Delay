# VVER-1200 Extended Station Blackout Transient — PCTRAN

**Project status:** Completed simulator run and supporting materials  
**Simulator:** PCTRAN VVER-1200

## Project overview

This repository preserves a PCTRAN-based extended station blackout (SBO) transient study using the VVER-1200 simulator model. The documented calculation begins from the normal-operation initial condition at 100% rated thermal power and follows the simulator response to approximately 1,800 s through successive runs.

**Scope clarification:** The materials in this repository document an extended SBO transient. They do not demonstrate a parametric study of operator-recovery delay, and no operator-recovery cases are claimed here. The repository name should therefore not be interpreted as evidence that delayed operator recovery was simulated.

## Repository contents

```text
README.md
manuscript/
  VVER1200_Extended_SBO_Transient_Manuscript.docx
data/
  SBO TH.xls
  1.xls
figures/
  B1.BMP
  B2.BMP
  B3.BMP
  B4.BMP
simulator_files/
  SB DOSE.mdb
  SB PLOT.mdb
  sbo PLOTS.mdb
  SB.dat
  aa.dat
  sbo.dat
```

## Data and supporting files

- `data/SBO TH.xls` — extended SBO transient export, reported as 366 time points and 96 output columns over 0–1,802.5 s.
- `data/1.xls` — additional PCTRAN Excel export, reported as 61 time points and 96 output columns.
- `figures/B1.BMP`–`B4.BMP` — original PCTRAN plot images supplied with the project materials.
- `manuscript/VVER1200_Extended_SBO_Transient_Manuscript.docx` — accompanying manuscript/report file.
- `simulator_files/` — original PCTRAN data and Microsoft Access support files. These files are retained under their supplied names and have not been modified.

The exported variables include reactor power and neutron flux, primary-system pressure and temperatures, pressurizer and steam-generator levels, flow variables, and safety-system indicators.

## Interpretation

The results are outputs from the PCTRAN VVER-1200 simulator model, not measurements from an operating nuclear power plant. They should be interpreted within the simulator's modelling assumptions and limitations. This repository does not establish plant-level safety margins or validate PCTRAN against a higher-fidelity system code or plant data.

## Reproducibility

The exported workbooks, original plot images, manuscript and simulator support files are provided for inspection. The repository preserves the supplied simulation record; it does not currently provide a complete automated workflow for rerunning the PCTRAN model from a clean installation.

## Research boundary

This repository should be distinguished from any separate LOCA/SBO study or future operator-recovery-delay cases. Such cases should only be described as completed after their corresponding simulator inputs, output data and analysis are added.
