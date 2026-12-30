# PRISM: Code and Data

This repository contains the source code, data and supplementary plots for the paper "prism-paper" by Alexander Maximilian Pflegerl, Jonas Stadelmann and Andreas Walter (2026).

## Contents
- `code/`  – scripts used for the analysis and figures
- `data/`  – data underlying the results
- `plots/` – further plots not included in the paper

## Requirements
- **Programming Language:** Python 3.10.13
- **Environment Management:** Conda (`JI_env.yml`)

### Key Packages
- **Quantum Chemistry & Cheminformatics:** `pyscf` (2.9.0), `pyberny` (0.6.3), `rdkit` (2025.3.2), `libxc` (7.0.0)
- **Scientific Computing & Data Analysis:** `numpy` (1.26.4), `scipy` (1.15.3), `pandas` (2.2.3), `pvlib` (0.12.0)
- **Data Storage & I/O:** `h5py` (3.13.0), `hdf5` (1.14.6), `requests` (2.32.3)
- **Visualization & Interactive Tools:** `matplotlib` (3.10.3), `pillow` (11.2.1), `ipython` (8.36.0)

## Usage
1. Clone the repository.
2. Recreate and activate the Conda environment using the provided `JI_env.yml` file:
   ```bash
   conda env create -f JI_env.yml
   conda activate JI_env
   ```
   *(Note: The exported `JI_env.yml` contains platform-specific build strings for Linux aarch64. On other platforms, you may need to install the core packages manually.)*
3. Run `[main script]` to reproduce the figures.

## Citation
If you use this material, please cite the paper and the archived version on Zenodo: https://doi.org/10.5281/zenodo.XXXXXXX

## License
- **Source code** (`code/`): [MIT License](LICENSE)
- **Data and plots** (`data/`, `plots/`): [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

Third-party material, if any, remains under its original license.
