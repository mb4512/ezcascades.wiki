[![pull requests](https://img.shields.io/github/issues-pr/mb4512/ezcascades.svg)](https://github.com/mb4512/ezcascades/pulls)
[![issues](https://img.shields.io/github/issues/mb4512/ezcascades.svg)](https://github.com/mb4512/ezcascades/issues/)
[![l## icense: CC0-1.0](https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)

Welcome to the Wiki for the cascades script collection. Here, we document the usage and features of the scripts.

# Features

This is a collection of Python scripts for driving the [LAMMPS Molecular Dynamics Simulator](https://github.com/lammps/lammps), compiled as a shared library, in order to simulate the evolution of microstructure under the influence of irradiation, simulated in the form of highly energetic atomic recoils. Simulation settings such as file paths, interatomic potential, system size, etc., are specified in json files, allowing for a quick and repeatable simulation setup. 

The collection contains the following scripts for high-dose simulations:
* [[ezcascades.py: High-dose simulations via overlap collision cascades|High‐dose:-collision-cacades]]
* [[ezcra.py: High-dose simulations via creation relaxation algorithm|High‐dose:-Creation-relaxation-algorithm]]

The collection also contains single-cascade scripts:
* [[geted.py: Single-cascade simulations for obtaining displacement threshold statistics|Single-cascade:-Displacement-threshold-statistics]]
* [[getcasc.py: Single-cascade simulations for obtaining Frenkel pair generation statistics|Single cascade:-Defect-generation-statistics]]
* [[getmelt.py: Single-cascade simulations for obtaining melt size statistics|Single cascade:-Melt-size-statistics]]

## High-dose simulations

### Overlap collision cacades

The **ezcascade.py** script drives high-dose overlap casacade simulation of single element materials and alloys, starting from the pristine crystal or a supplied structure, at thermal or athermal conditions, under displacement or stress constraints. The script enables simulation of large-scale high-dose microstructures through initialisation of multiple non-overlapping recoils per cascade iteration, with each iteration propagating the dose by a fixed dose increment. Supports automated checkpointing and restarting.

This repository includes a script for converting [SRIM](http://www.srim.org/) electronic stopping tables to the format supported by LAMMPS.

Usage is documented on the [[Collision cascades script|High‐dose:-collision-cacades]] Wiki page.

### Creation relaxation algorithm

The **ezcra.py** script drives high-dose simulations much like the **ezcascades.py**, however here this is done using the [creation relaxation algorithm](https://doi.org/10.1103/PhysRevMaterials.4.023605) (CRA). In CRA, irradiation is simulated by displacing randomly selected atoms to random positions in the system, thereby generating a Frenkel pair. In between displacements, the system is relaxed using the method of conjugate gradients. These simulations are athermal, i.e. the temperature must be 0.
 
Usage is documented on the [[Creation relaxtion algorithm script|High‐dose:-Creation-relaxation-algorithm]] Wiki page.

## Single cascade simulations

### Displacement threshold statistics

The **geted.py** script drives single-cascade simulations for sampling displacement threshold energies. The script drives multiple LAMMPS instances in parallel, with each instance running on a single thread. The user specifies a range of recoil energies to sample and the number of samples. A randomly chosen atom in the system is displaced in a random direction. After some propagation, the system is relaxed using the method of conjugate gradients, after which the script writes the recoil energy, the recoil kick direction, and the number of resultant Frenkel pairs to a log file.

The script supports single element materials and alloys. Regarding alloys, note that the script presently does not report the atomic species of the displaced or interstitial atom, and hence only system-averaged displacement threshold energies can be inferred.

This repository includes a Jupyter Notebook (`./analysis/edenergy-pure.ipynb` and `./analysis/edenergy-alloy.ipynb`) for analysing the resultant data, accounting for bcc, fcc, and hcp crystal symmetries.

Usage is documented on the [[Displacement threshold energy script|Single-cascade:-Displacement-threshold-statistics]] Wiki page.

### Frenkel pair generation statistics

The **getcasc.py** script drives single-cascade simulations for obtaining Frenkel pair generation statistics as needed for the [arc-dpa](https://doi.org/10.1038/s41467-018-03415-5) or [modified arc-dpa](https://doi.org/10.1103/PhysRevMaterials.5.073602) model. The user specifies the recoil energy and desired standard error, and the script will perform cascade simulations until its has generated enough Frenkel pair data to reach the specified standard error. The Frenkel pairs are obtained with Wigner-Seitz analysis.

This repository includes a Jupyter Notebook (`./analysis/cascade-pure.ipynb` and `./analysis/cascade-alloy.ipynb`) for analysing the resultant data and extracting the arc-dpa parameters. Note that **geted.py** should be ran first to obtain the minimum and average displacement threshold energies, as they are not free parameters. 

Usage is documented on the [[Defect generation statistics script|Single cascade:-Defect-generation-statistics]] Wiki page.

### Cascade melt size statistics

The **getmelt.py** script drives single-cascade simulations for obtaining statistics on the maximum size of the molten region as needed for the [high-dose vacancy saturation](https://doi.org/10.1038/s41598-022-27087-w) model. The user specifies the recoil energy and the script will perform cascade simulations. The size of the melt is identified by filtering out atoms in a [crystalline state](https://static-content.springer.com/esm/art%3A10.1038%2Fs41598-022-27087-w/MediaObjects/41598_2022_27087_MOESM1_ESM.pdf).

This repository includes a Jupyter Notebook (`./analysis/cascade-pure.ipynb` and `./analysis/cascade-alloy.ipynb`) for analysing the resultant data and extracting the melt parameters. Note that **geted.py** should be ran first to obtain the minimum and average displacement threshold energies, as they are not free parameters. 

Usage is documented on the [[Melt size statistics script|Single cascade:-Melt-size-statistics]] Wiki page.

