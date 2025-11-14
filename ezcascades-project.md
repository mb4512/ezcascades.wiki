[![pull requests](https://img.shields.io/github/issues-pr/mb4512/ezcascades.svg)](https://github.com/mb4512/ezcascades/pulls)
[![issues](https://img.shields.io/github/issues/mb4512/ezcascades.svg)](https://github.com/mb4512/ezcascades/issues/)
[![l## icense: CC0-1.0](https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)

Welcome to the Wiki for the cascades script collection. Here, we document the usage and features of the scripts.

*Fri 7 Nov 2025: This Wiki is a work in progress!*

# Features

This is a collection of Python scripts for driving the [LAMMPS Molecular Dynamics Simulator](https://github.com/lammps/lammps), compiled as a shared library, in order to simulate the evolution of microstructure under the influence of irradiation, simulated in the form of highly energetic atomic recoils. Simulation settings such as file paths, interatomic potential, system size, etc., are specified in json files, allowing for a quick and repeatable simulation setup. 

The collection contains the following scripts for high-dose simulations:
* [[ezcascades.py: high-dose simulations via overlap collision cascades|High‐dose-simulations]]
* `ezcra.py`: high-dose simulations via the creation-relaxation method

The collection also contains single-cascade scripts
* `geted.py`:   single-cascade simulations for obtaining displacement threshold statistics
* `getcasc.py`: single-cascade simulations for obtaining Frenkel pair generation statistics
* `getmelt.py`: single-cascade simulations for obtaining cascade melt size statistics

## High-dose simulations: overlap collision cacades

The `ezcascade.py` script drives high-dose overlap casacade simulation of single element materials and alloys, starting from the pristine crystal or a supplied structure, at thermal or athermal conditions, under displacement or stress constraints. The script enables simulation of large-scale high-dose microstructures through initialisation of multiple non-overlapping recoils per cascade iteration, with each iteration propagating the dose by a fixed dose increment. Supports automated checkpointing and restarting.

This repository includes a script for converting [SRIM](http://www.srim.org/) electronic stopping tables to the format supported by LAMMPS.

Usage is documented on the [[High‐dose simulations|High‐dose-simulations]] Wiki page, including input parameters and example workflows (*TODO*).

## Single cascade simulations

The `geted.py` script ...**TODO**

Usage is documented on the **TODO** Wiki page including input parameters and example workflows.

The `getcasc.py` script ...**TODO**

Usage is documented on the **TODO** Wiki page including input parameters and example workflows.

The `getmelt.py` script ...**TODO**

Usage is documented on the **TODO** Wiki page including input parameters and example workflows.

# Installation

To get started, you need to build LAMMPS with the EXTRA-FIX package for electronic stopping, and optionally with the MANYBODY package to enable embedded atom model potentials (or other for machine-learned potentials). LAMMPS must be compiled as a shared library linked to Python 3+ with the numpy, scipy, and mpi4py packages. See the [LAMMPS documentation](https://docs.lammps.org/Python_head.html) for more information on how to set this up. To avoid compatability issues, the Python environment should be set up with the same modules (compilers, MPI version, ...) used for compiling the LAMMPS shared library. In many HPC systems, you can set up the Python environment locally as a virtual environment, installing the neccessary package via the `pip` command. 

Once LAMMPS is set up, clone this repository
```shell
$ git clone https://github.com/mb4512/ezcascades.git
```

You can test if your Python, mpi4py, LAMMPS environment works with the script **TODO**
```shell
$ mpirun -n 4 python tests/mpitest.py 
```
Note that some HPC systems do not permit executing parallel processes on the login node. In that case, you can test the configuration by submitting this script as a batch job.

# Project file structure

This project contains the following files, scripts, and folders:

```
ezcascades
├── diag/                       # Holds diagnostic output files from simulations
├── initial/                    # Contains initial atomic structures (e.g. data.perf10shear.zip) to start simulations from
├── jobs/                       # Includes job submission scripts (e.g. for HPC schedulers)
├── json/                       # Stores JSON files (e.g. example_tungsten.json) that define simulation input parameters
├── lib/                        # Contains helper Python modules and functions (e.g., helperfuncs.py) used by the main script
├── log/                        # Default directory for storing simulation log files
├── pkafiles/                   # Stores recoil energy spectra (Primary Knock-on Atom files) used to initiate cascades
├── stoppingfiles/              # Contains electronic stopping power data tables (e.g., W-W.dat) for different materials
|   ├── make_stopping_table.py      # Python script for converting SRIM stopping energy table to LAMMPS stopping file format
|   └── example.sh                  # Example scripts on how to use make_stopping_table.py
├── LICENSE                     # Software license file (CC0-1.0)
├── README.md                   # This very README file
├── ezcascades.py               # Python script for running high-dose overlapping cascade simulations
├── getcasc.py                  # Python script for running single-cascade defect generation simulations
├── getmelt.py                  # Python script for running single-cascade melt size simulations
└── geted.py                    # Python script for running displacement threshold energy simulations
```



