# eOpenModels

Open models of energy systems, made with [eASiMOV](https://easimov.com) by the research group [Energy System Analysis (ESA)](https://www.iai.kit.edu/english/groups_4104.php) at the Karlsruhe Institute of Technology (KIT). The files are on Zenodo, each DOI leads there.

## Distribution grid

**[Open Data and Optimization-Driven GIS-based Generation of Residential Distribution Grid Models](https://publikationen.bibliothek.kit.edu/1000199866)**\
Janecke, L.; Çakmak, H. K.; Hagenmeyer, V.\
2026, December 1. [doi:10.5281/zenodo.24715742](https://doi.org/10.5281/zenodo.24715742)

A 20 kV / 400 V grid model of Bergwald, a residential district of Karlsruhe with 241 buildings. It was generated from OpenStreetMap data. The grid has six substations on one 20 kV ring, and every building has a load, PV and battery model.

The `.pfd` file opens in DIgSILENT PowerFactory 2021 or later. [ePowCoRe](https://github.com/KIT-IAI/ePowCoRe) converts it to other formats.

## District heating grid

**[Open Data and GIS-based District Heat Grid Model Design for Time-Series Simulation](https://publikationen.bibliothek.kit.edu/1000199720)**\
Tüzün, F.; Çakmak, H. K.; Hagenmeyer, V.\
2026, November 30. [doi:10.5281/zenodo.24683280](https://doi.org/10.5281/zenodo.24683280)

A simulation model of the heating grid of a residential quarter, as an FMU that runs in any FMI tool. It comes with the heat demand of every building for one year in steps of 15 minutes, and with two maps of the grid that open in the browser.

## Licence

[CC BY 4.0](LICENSE). Please cite the DOI when you use a model.

Map data © OpenStreetMap contributors. The tiles of the two maps are © Esri and © OpenTopoMap.
