# Apathy and motor cortex neurophysiology: data and code
## Authors
Jabouille F, Boisgontier MP, Farajzadeh A

## Overview
This repository contains the code and materials used to analyze the relationship between transcranial magnetic stimulation (TMS) and apathy.

## Content
2026-12-06_tms-apathy.Rmd: Script used for data preprocessing, statistical analyses, and visualization.

20260318_data_tms-apathy.csv: Data files required to reproduce the analyses.

README.md: Project description and instructions.

## Usage
Clone the repository: git clone https://github.com/Boisgontier-Lab/TMS-apathy.git

Open the main script in R or RStudio.

Run the scripts in the appropriate order (see comments within files).

## Reproducibility
This repository is intended to promote transparent and reproducible research.
All analyses can be reproduced using the provided scripts and (when available) data.

## License
This project is licensed under the MIT License. See the LICENSE file for details.

## Reproducibility and R environment

R package dependencies and versions are documented in `renv.lock`, generated using the [`renv`](https://rstudio.github.io/renv/) package. To reproduce the R environment used for the analysis, open the project in RStudio and run:

```r
install.packages("renv")
renv::restore()
```

This will install the package versions recorded in `renv.lock`.
