# VVER-1200 Extended Station Blackout (SBO) — PCTRAN (Project ongoing)

## Project overview

This repository directory contains the completed project materials for a PCTRAN-based extended station blackout (SBO) transient simulation of a VVER-1200 reactor model. The calculation starts from the normal-operation initial condition at 100% rated thermal power and continues to approximately 1,800 s through successive simulator runs.

The files are organized to keep the manuscript, exported simulation data, original plot images, and PCTRAN support files separate.

## Repository contents

```text
VVER1200-Extended-SBO-PCTRAN/
├── README.md
├── manuscript/
│   └── VVER1200_Extended_SBO_Transient_Revised_Manuscript.docx
├── data/
│   ├── SBO TH.xls
│   └── 1.xls
├── figures/
│   ├── B1.BMP
│   ├── B2.BMP
│   ├── B3.BMP
│   └── B4.BMP
└── simulator_files/
    ├── aa.dat
    ├── sbo.dat
    ├── SB.dat
    ├── sbo PLOTS.mdb
    ├── SB PLOT.mdb
    └── SB DOSE.mdb
```

## File descriptions

### Manuscript
- `manuscript/VVER1200_Extended_SBO_Transient_Revised_Manuscript.docx` — project report/manuscript supplied with this archive. Its wording has been retained without editing.

### Exported data
- `data/SBO TH.xls` — extended SBO transient export; 366 recorded time points and 96 output columns, covering 0–1,802.5 s.
- `data/1.xls` — additional PCTRAN Excel export; 61 recorded time points and 96 output columns.

The exported variables include reactor power and neutron flux, primary-system pressure and temperatures, pressurizer and steam-generator levels, flow variables, and safety-system indicators.

### Figures
- `figures/B1.BMP` to `figures/B4.BMP` — original PCTRAN baseline plot images supplied with the project archive.

### PCTRAN support files
- `simulator_files/*.mdb` — Microsoft Access database files supplied with the project archive.
- `simulator_files/*.dat` — small PCTRAN data/configuration files supplied with the project archive.

These files are preserved under their original filenames. Their internal contents have not been modified.

## Scope and interpretation

The results are outputs from the PCTRAN VVER-1200 simulator model, not measurements from an operating nuclear power plant. The repository preserves the completed reference SBO calculation and its supporting project files. It does not claim that unperformed operator-recovery cases were simulated.

## Reproducibility and file integrity

The original exported workbooks and simulator support files are included so that the reported values and project setup can be inspected. The manuscript and raw project files are kept separate from the original figure images.

