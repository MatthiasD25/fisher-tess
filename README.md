# fisher-tess

This repository contains the analysis code used to generate the results and figures presented in:

**A New Probe of Dark Matter Subhalos: Stellar Aberration with Wide-Field Surveys** 

Journal TBA: DOI

arXiv: [2608.23795](https://arxiv.org/abs/2608.23795)

*If you use this software in your research, please cite the publication listed above.*

## Repository contents

The repository provides tools to:

- generate apparent stellar aberration trails including TESS's orbital motion and DM-induced accelerations (see "Star_trails_jpl.ipynb"),
- identify bright TESS targets observed in the continuous viewing zones (CVZ) around the ecliptic poles (see "Get_reduced_TIC.ipynb", "Get_TICIDs_per_sector.py", and "Find_CVZ_TICIDs.ipynb"),
- reduce the full PLATO Input Catalog for LOPS2 to the required information for the selected targets (see "Get_reduced_PIC.ipynb"),
- compute acceleration sensitivities from the stars' sky distribution and TESS's as well as PLATO's observing characteristics using a Fisher-information approach (see "Fisher_analysis_TESS.ipynb" and "Fisher_analysis_PLATO.ipynb"),
- derive constraints on detectable DM subhalo masses and distances and compare it with existing constraints (see "Reachable_parameter_space_TESS+PLATO.ipynb").

The repository also contains:

- TESS spacecraft ephemerides from JPL Horizons for the first two operational orbits ("data"),
- the 68% and 95% confidence regions for a hypothetical Planet Nine by [Brown+2021](https://arxiv.org/abs/2108.09868) ("data"),
- the 75%-sky, 95%-confidence binary-pulsar timing exclusion limit by [Wang+2026](https://arxiv.org/abs/2609.29162) ("data"),
- figures presented in the associated publication ("figures_draft"),
- csv.files containing all TESS targets with Tmag $\leq$ 10 for each sector, as well as for the southern and northern CVZs ("tic"),
- csv.files containing all or only the brightest 5% of PLATO's LOPS2-tPIC-P5 targets ("pic").

## Data sources

The analysis uses publicly available data from:

- TESS Input Catalog (TIC):   
  MAST  
  https://archive.stsci.edu/tess/tic_ctl.html

- TESS spacecraft ephemerides:  
  JPL Horizons  
  https://ssd.jpl.nasa.gov/horizons/

- PLATO Input Catalog (PIC):   
  ESA - COSMOS  
  https://www.cosmos.esa.int/web/plato/plato-input-catalogue

## Requirements

The code requires the following Python packages:

- numpy
- pandas
- matplotlib
- astropy
- sys
- re
- os
- [tess-point](https://github.com/tessgi/tess-point)
- (alphashape)
- (multiprocessing)

## License
See LICENSE file.
