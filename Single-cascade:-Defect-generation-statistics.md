# getcasc.py

LAMMPS Python script for simulating defect generation statistics

## Features

The getcasc.py script drives single-cascade simulations for obtaining Frenkel pair generation statistics as needed for the [arc-dpa](https://doi.org/10.1038/s41467-018-03415-5) or [modified arc-dpa](https://doi.org/10.1103/PhysRevMaterials.5.073602) model. The script supports the simulation of single element materials and alloys, starting from the pristine crystal or a supplied structure. A randomly chosen atom in the system is displaced in a random direction. After some propagation, the system is relaxed using the method of conjugate gradients, after which the Frenkel pair content is analysed using the Wigner-Seitz method. The number of resultant Frenkel pairs are written to a log file.

The `json/*.json` files contains materials parameters, simulation settings, and paths to important files and directories, such as the EAM potential file and the scratch directory. Update the paths as appropriate for your system. The `json` file acts as the input file for the simulation, enabling the running of multiple similar simulations without having to manually edit the Python script. 

The user specifies the recoil energy and desired standard error, and the script will perform cascade simulations until its has generated enough Frenkel pair data to reach the specified standard error.

This repository includes a Jupyter Notebook (./analysis/cascade-pure.ipynb and ./analysis/cascade-alloy.ipynb) for analysing the resultant data and extracting the arc-dpa parameters. Note that geted.py should be ran first to obtain the minimum and average displacement threshold energies, as they are not free parameters.

## Running the code

To start an example cascade run in an alloy, first ensure that the NiFeCr potential is available, here taken from the [NIST Interatomic Potentials repository](https://www.ctcms.nist.gov/potentials/). The following example requires the `FeNiCr_ArturV3.eam` potential by [Béland et al. (2017)](https://doi.org/10.1016/j.cpc.2017.05.001). Update the path to the potential in `json/NiFeCr_fpsample.json`, then run the script as follows:

```
mpirun -n 8 python3 getcasc.py json/NiFeCr_fpsample.json -epka 1000.0 -bdim 32 32 32
```

While simulation settings, alloy composition, and file paths are already given the json/NiFeCr_fpsample.json file, these simulations take in additional command line parameters. The above command will perform single-cascade simulations with 1000 eV recoil energy (`epka`) in a system of size 32x32x32 (`bdim`) until the desired standard error (default value: 5%) in the mean number of generated Frenkel pairs is reached.

As the simulation runs, the resultant number of interstitials and vacancies is appended to a logfile at `log/NiFeCr_fpsample.1000.0eV.log`. The simulation can be stopped and restarted at any time. The script checks if the desired tolerance has already been reached and may terminate the simulation.

A sample job submission file for this simulation for the [CSD3](https://www.csd3.cam.ac.uk/) Sapphire partition is given in `jobs/NiFeCr_fpsample.job`, including some example energy sampling ranges. 

## Important files and files created during the run

Below, we list the relevant files involved in the 'example_tungsten' simulation, including files that have been created as part of the run:

```
ezcascades
├── analysis/
|   └── cascade-alloy.ipynb          # (analysis) Jupyter notebook for processing Frenkel pair generation statistics 
├── diag/                      
|   ├── NiFeCr_fpsample.out          # (output) Batch job output file, contains LAMMPS and slurm output
|   └── NiFeCr_fpsample.err          # (output) Batch job  error file, contains LAMMPS and slurm errors
├── jobs/                       
|   └── job/NiFeCr_fpsample.job      # (script) Batch job submission script
├── json/                       
|   └── NiFeCr_fpsample.json         # (input) Simulation input script, contains file paths and simulation settings
├── log/                        
|   └── NiFeCr_fpsample.1000.0eV.log # (output) Log file, contains number of generated Frenkel pairs for each iteration
├── stoppingfiles/              
|   └── NiFeCr.dat                   # (input) Electronic stopping file for LAMMPS
└── getcasc.py                       # (script) Python script for running displacement threshold energy simulations
```

Note that the diagnostic files `diag/NiFeCr_fpsample.out` and `diag/NiFeCr_fpsample.err` are only generated if the simulation is submitted as a batch job (`NiFeCr_fpsample.job`). In that case, the terminal output and error messages generated when running the script are forwarded to these files.

## Input files

### JSON simulation input file

The input file currently supports the following flags:

### Paths

* **job_name (string)**: Name of this simulation. This is used as the prefix for exported data and log files, as well as the name of the directory containing exported snapshots in the scratch directory. This should be a unique name for every simulation in a given simulation and scratch directory, otherwise data will be overwritten.  
Example value: `"job_name": "NiFeCr_fpsample"`

* **potential_path (string, mandatory)**: Path to directory containing the interatomic potential file. Useful when the potentials are stored in a central directory on your system.  
Example setting: `"potential_path": "~/Simulations/EAMPotentials/"`

* **potential (string)**: File name of the interatomic potential to be used for this simualation. The potential file should be contained in the **potential_path** directory.  
Example setting: `"potential": "FeNiCr_ArturV3.eam"`

* **scratch_dir (string)**: Path to directory where simulation snapshots will be stored (string). Here, a directory named **job_name** will be created, to which the simulation dump and restart files are written. On an HPC system, this would typically be the scratch directory.  
Example setting: `"scratch_dir": "/scratch/"`

* **sim_dir (string)**: Path to simulation directory. Paths to log files, stopping power files, and pka files, are typically given relative to this directory. This is typically the directory containing this repository.  
Example setting: `"sim_dir": "~/git/ezcascades/"`

### Simulation settings

* **write_data (0 or 1)**: If this flag is set to 1, then LAMMPS data files are written before and after each cascade, one for each iteration. This some other properties of interest need to be obtained through a post-processing step.  
Example setting: `"write_data": 0`

* **target_stderr (float)**: Target standard error for mean number of Frenkel pairs (in \%). After each cascade simulation, the total generated data is fetched from the log file to compute the mean number of FPs and the standard error. The simulation will be stopped if either the target standard error is reached or the maximum number of cascade runs is exceeded.  
Example setting: `"target_stderr": 5.0` 

* **maxruns (integer)**: Maximum number of single cascade runs to perform. After each cascade simulation, the total generated data is fetched from the log file to compute the mean number of FPs and the standard error. The simulation will be stopped if either the target standard error is reached or the maximum number of cascade runs is exceeded.  
Example setting: `"maxruns": 100` 

### Atom properties

* **composition (Python dictionary format)**: Atomic composition of the system, useful for creating random alloys. If the potential is for system containing multiple elements, make sure that the element indices in this dictionary are consistent with the order in which the elements appear in the interatomic potential file.  
Example settings: `"composition": {"1": 1.0}`, or `"composition": {"1": 0.094, "2": 0.714, "3": 0.192}`

* **masses (Python dictionary format)**: Atomic masses of the elements in the potential. As for the composition setting, the element indices must be consistent with the interatomic potential file.  
Example settings: `"masses": {"1": 183.84}`, or `"masses": {"1": 58.6934, "2": 55.845, "3": 51.9961}`  

* **znums (Python dictionary format)**: Charge number of the elements appearing in the system. As for the composition setting, the element indices must be consistent with the interatomic potential file.  
Example settings: `"znums": {"1": 74}`, or `"znums": {"1": 28, "2": 26, "3": 24}`

### Relaxation settings

* **freebox (list containing elements ["x", "y", "z"])**: The box dimensions listed here will be relaxed to the stress specified in *boxstress* before the simulation. This is useful if an alloy is sampled. Non-orthogonal simulation boxes are presently not supported.  
Example setting: `"freebox": ["x", "y", "z"]` for free relaxation, `"freebox": []` for fixed displacement conditions

* **boxstress (3x1 list of floats)**: Simulation box stresses in x, y, and z direction (GPa). This flag specifies external stresses to which the system dimensions is relaxed, if specified with the **freebox**. If **boxstress** is not given, then a default value of [0.0, 0.0, 0.0] will be used. Non-orthogonal simulation boxes are presently not supported.  
Example setting: `"boxstress": [0.0, 0.0, 0.0]`

* **runCG (0 or 1)**: Flag whether system is to be relaxed to a local energy minimum after the cascade simulation. If 1, then after completion of a cascade iteration, the atomic velocities are zeroed and the atomic coordinates relaxed using the method of conjugate gradients. The Wigner-Seitz defect analysis is performed afterwards.  
Example setting: `"runCG": 1` for CG relaxation, or `"runCG": 0` for no CG relaxation

* **max_steps (integer)**: Maximum number of conjugate gradient relaxation steps.  
Example setting: `"max_steps": 500000`

* **etol (string)**: Relative energy convergence criterion for conjugate gradient relaxation.  
Example setting: `"etol": "1e-12"`

### Electronic stopping model

* **stoppingfile (string)**: Path to file (relative to **sim_dir**) containing the electronic stopping table for LAMMPS `fix electron/stopping` command. These can be generated from SRIM's stopping tables using the `make_stopping_table.py` script.  
Example setting: `"stoppingfile": "./stoppingfiles/NiFeCr.dat"` 

* **electronic_stopping_threshold (float)**: Minimum kinetic energy (in eV) above which electronic stopping is applied. 
Example setting: `"electronic_stopping_threshold": 10.0`

### Thermostat and Barostat settings

* **melting_temperature (float)**: Approximate melting temperature (in Kelvin) of the material. Atoms with temperature above **melting_temperature** are not subjected to low ionic velocity damping represented by the Langevin thermostat.  
Example setting: `"melting_temperature": 2000.0`

* **langevin_damping_time (float)**: Dampening time (in ps) for the Langevin thermostat acting on slow atoms. This number should be chosen to appoximately represent the electron−phonon coupling timescale (https://doi.org10.1088/0953-8984/27/14/145401).  
Example setting: `"langevin_damping_time": 5.0` 

**FLAGS BELOW NOT YET SUPPORTED. SIMULATIONS ARE PERFORMED WITH RELAXED CONFIGURATIONS**  
**TODO: implement affine mapping to Wigner-Seitz analysis to allow for varying box dimensions**

* **temperature (float)**: Thermostat temperature (in Kelvin) at which the simulation is maintained. The thermostat is a Langevin thermostat, acting on atoms with a temperature below **melting_temperature**. This is to avoid applying the damping term, which is essentially an
approximate representation of electron−phonon coupling in the low ionic velocity limit (https://doi.org10.1088/0953-8984/27/14/145401), to atoms that are likely to be in a molten environment (where electronic conductivity should be close to zero) or part of a collision cascade in the ballistic phase (where the high ionic velocity limit should apply).  
Example setting: `"temperature": 300.0` 

* **thermalisation_time (float)**: Thermalisation time (in ps) for the system. If **temperature** > 0.0, then the system will be thermalised before the very first cascade iteration. This time should be long enough to let the system equilibrate.  
Example setting: `"thermalisation_time": 50.0`

* **barostat_damping_time (float)**: Dampening time (in ps) for the Nose-Hoover thermostat. In thermal simulations (**temperature** > 0.0), the barostat is used to maintain the simulation box stress constraints.  
Example setting: `"barostat_damping_time": 50.0`

### Cascade iteration completion criteria 

* **maxtemperature (float)**: Maximum system temperature (in Kelvin) before a recoil energy sample simulation is permitted to be terminated. This parameter can be used to ensure that the system cools down to a specified maximum temperature before the next cascade iteration. This number should not be lower than **temperature**, otherwise the cascade iteration is unlikely to complete. Set this number to a very large value to strictly complete the simulation after a set amount of propagation time (**minruntime**). Only when the cascade propagation time exceeds **minruntime** and the system temperature subceeds **maxtemperature** will the propagation stop.  
Example setting: `"maxtemperature": 10000000.0` 

* **minruntime (float)**: Maximum time (in ps) that each simulation is propagated for. This parameter is used to ensure that each iteration progresses for a set amount of time (with a very minor degree of variability due to the use an adaptive time-step). Only when the propagation time exceeds **minruntime** and the system temperature subceeds **maxtemperature** will the system be analysed for Frenkel pairs.  
Example setting: `"minruntime": 5.0`

### Simulation cell settings

The following settings are used to intialise the single crystal if no initial structure (see **initial**) is supplied. The vectors given in **ix**, **iy** and **iz** should form a right-handed basis set. The simulation box is then spanned by the vectors **nx**\***ix**, **ny**\***iy**, and **nz**\***iz**. If the EAM potential specifies an HCP structure, the vectors are ignored and an orthogonal simulation cell is built. 

* **nx (float)**: Number of repeats of **ix** lattice vectors. This value is overwritten by the `bdim` command line argument!  
Example setting: `"nx": 10` 

* **ny (float)**: Number of repeats of **iy** lattice vectors. This value is overwritten by the `bdim` command line argument!  
Example setting: `"ny": 10` 

* **nz (float)**: Number of repeats of **iz** lattice vectors. This value is overwritten by the `bdim` command line argument!  
Example setting: `"nz": 10` 

* **ix (3x1 list of floats)**: First lattice vector (lattice units) spanning the simulation box.  
Example setting: `"ix": [1,0,0]` 

* **iy (3x1 list of floats)**: Second lattice vector (lattice units) spanning the simulation box.  
Example setting: `"iy": [0,1,0]` 

* **iz (3x1 list of floats)**: Third lattice vector (lattice units) spanning the simulation box.  
Example setting: `"iz": [0,0,1]`
