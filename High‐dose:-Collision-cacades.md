# ezcascades.py

LAMMPS Python script for simulating high-dose irradiation damage

Full details of the method are available at:
* Simultaneous cascades for large-scale high dose simulation (2022): [10.1103/PhysRevMaterials.6.063601](https://doi.org/10.1103/PhysRevMaterials.6.063601)
* Varying recoil energies in different materials (2023):             [10.1038/s41598-022-27087-w](https://doi.org/10.1038/s41598-022-27087-w)
* Cascades with recoil energies drawn from a spectrum (2024):        [10.1038/s43246-024-00655-5](https://doi.org/10.1038/s43246-024-00655-5)


## Features

The `ezcascades.py` script drives the [LAMMPS Molecular Dynamics Simulator](https://github.com/lammps/lammps) to simulate the evolution of microstructure under the influence of irradiation, simulated in the form of highly energetic atomic recoils. The script supports the simulation of single element materials and alloys, starting from the pristine crystal or a supplied structure, at thermal or athermal conditions, under displacement or stress constraints. The script enables simulation of large-scale high-dose microstructures through initialisation of multiple non-overlapping recoils per cascade iteration, with each iteration propagating the dose by a fixed dose increment. The repository comes with a script to convert [SRIM](http://www.srim.org/) electronic stopping tables to the format supported by LAMMPS.

Recoil energies are randomly drawn from a file containing representative recoil energies (in eV). For example, the file can contain just a single line to simulate mono-energetic recoil energies, or thousands of rows of recoil energies extracted from SRIM's `COLLISIONS.TXT`. The recoils are initialised such that their cascade heat spikes are unlikely to overlap spatially, thereby avoiding spurious coincidental recoil events.

The script writes regular log and restart files from which the simulation can be restarted simply by executing it again. The `json/*.json` files contains materials parameters, simulation settings, and paths to important files and directories, such as the EAM potential file and the scratch directory. Update the paths as appropriate for your system. The `json` file acts as the input file for the simulation, enabling the running of multiple similar simulations without having to manually edit the Python script.

## Running the code

To start an example overlapping cascade simulation in tungsten from the terminal, first ensure that a tungsten EAM potential is available, for example taken from the [NIST Interatomic Potentials repository](https://www.ctcms.nist.gov/potentials/). The following example requires the `W_MNB_JPCM17.eam.fs` potential by [Mason et al. (2017)](https://doi.org/10.1088/1361-648X/aa9776). Update the path to the potential in `json/example_tungsten.json`, then run the script as follows:

```
mpirun -n 8 python3 ezcascades.py json/example_tungsten.json
```

As the simulation runs, some output is written to a logfile at `log/example_tungsten.log` (iteration, dose, pxx, pyy, ..., lx, ly, lz). Additionally, dump files are written every few iterations to the scratch directory. When the `simulation_clear` flag is set to zero in `json/example_tungsten.json`, the simulation can be stopped and restarted from the last snapshot. Otherwise, the dump and log files are deleted if the simulation is restarted, leading to a new clean simulation. 

A sample job submission file for this simulation for the [CSD3](https://www.csd3.cam.ac.uk/) Sapphire partition is given in `jobs/example_tungsten.job`. Another example is given in `jobs/data_initial.job`, which runs cascade simulations from an initial configuration in a 1 million atom system (unzip `initial/data.perf10shear.zip` first).

## Important files and files created during the run

Below, we list the relevant files involved in the 'example_tungsten' simulation, including files that have been created as part of the run:

```
ezcascades
├── data/
|   ├── example_tungsten.0.dump   # (output) snapshot after system initialisation/equilibration
|   ├── example_tungsten.1.dump   # (output) snapshot after 1st cascade iteration
|   ├── example_tungsten.2.dump   # (output) snapshot after 2nd cascade iteration
|   ├── ...                       
|   └── example_tungsten.restart  # (output) Latest snapshot in data format for restarting the simulation
├── diag/                      
|   ├── example_tungsten.out      # (output) Batch job output file, contains LAMMPS and slurm output
|   └── example_tungsten.err      # (output) Batch job  error file, contains LAMMPS and slurm errors
├── jobs/                       
|   └── job/example_tungsten.job  # (script) Batch job submission script (TODO)
├── json/                       
|   └── example_tungsten.json     # (input) Simulation input script, contains file paths and simulation settings
├── log/                        
|   ├── example_tungsten.log      # (output) Log file, contains iteration, dose (dpa), energy, pressure, etc., data for each iteration
|   └── example_tungsten.pka      # (output) Log file, contains recoil energies drawn from recoil energy file for each iteration
├── pkafiles/
|   └── 100.0eV.pka               # (input) List of recoil energies to draw from, here mono-energetic 100 eV
├── stoppingfiles/              
|   └── W-W.dat                   # (input) Electronic stopping file for LAMMPS
└── ezcascades.py                 # (script) Python script for running high-dose overlapping cascade simulations
```

Note that the diagnostic files `diag/example_tungsten.out` and `diag/example_tungsten.err` are only generated if the simulation is submitted as a batch job (`example_tungsten.job`). In that case, the terminal output and error messages generated when running the script are forwarded to these files.

## Input files

### JSON simulation input file

The input file currently supports the following flags:

### Paths

* **job_name (string)**: Name of this simulation. This is used as the prefix for exported data and log files, as well as the name of the directory containing exported snapshots in the scratch directory. This should be a unique name for every simulation in a given simulation and scratch directory, otherwise data will be overwritten.  
Example value: `"job_name": "example_tungsten"`

* **potential_path (string, mandatory)**: Path to directory containing the interatomic potential file. Useful when the potentials are stored in a central directory on your system.  
Example setting: `"potential_path": "~/Simulations/EAMPotentials/"`

* **potential (string)**: File name of the interatomic potential to be used for this simualation. The potential file should be contained in the **potential_path** directory.  
Example setting: `"potential": "W_MNB_JPCM17.eam.fs"`

* **scratch_dir (string)**: Path to directory where simulation snapshots will be stored (string). Here, a directory named **job_name** will be created, to which the simulation dump and restart files are written. On an HPC system, this would typically be the scratch directory.  
Example setting: `"scratch_dir": "/scratch/"`

* **sim_dir (string)**: Path to simulation directory. Paths to log files, stopping power files, and pka files, are typically given relative to this directory. This is typically the directory containing this repository.  
Example setting: `"sim_dir": "~/git/ezcascades/"`

* **initial (string or 0)**: Path to LAMMPS data or dump file to be used as the initial structure. If this is set to "0", "[]", or any other object Python interprets as False, the system will be initialised as a single crystal according to the simulation cell settings defined below.  
Example setting: `"initial": "initial/data.perf10shear.data"`, or `"initial": 0` for no initial structure].

* **initialtype ("dump" or "data")**: If **initial** is given, this flag tells the script whether the initial structure snapshot is in LAMMPS "dump" or "data" format.  
Example setting: `"initialtype": "dump"`

### Atom properties

* **composition (Python dictionary format)**: Atomic composition of the system, useful for creating random alloys. If the potential is for system containing multiple elements, make sure that the element indices in this dictionary are consistent with the order in which the elements appear in the interatomic potential file.  
Example settings: `"composition": {"1": 1.0}`, or `"composition": {"1": 0.094, "2": 0.714, "3": 0.192}`

* **masses (Python dictionary format)**: Atomic masses of the elements in the potential. As for the composition setting, the element indices must be consistent with the interatomic potential file.  
Example settings: `"masses": {"1": 183.84}`, or `"masses": {"1": 58.6934, "2": 55.845, "3": 51.9961}`  

* **znums (Python dictionary format)**: Charge number of the elements appearing in the system. As for the composition setting, the element indices must be consistent with the interatomic potential file.  
Example settings: `"znums": {"1": 74}`, or `"znums": {"1": 28, "2": 26, "3": 24}`

### Data export settings

* **write_data (0 or 1)**: If set to 1, simulation snapshots will be exported over the course of the run. The dump files are exported in the path **scratch_dir/job_name/**.  
Example setting: `"write_data": 0` for no, or `"write_data": 1` for yes

* **simulation_clear (0 or 1)**: If set to 1, the simulation will begin with deleting all previous snapshots in **scratch_dir**/**job_name**/, clear the log files **sim_dir**/log/**job_name**.log and **sim_dir**/log/**job_name**.pka. This will cause the simulation to start a fresh run. If set to 0, the script will instead look for a restart file (**scratch_dir**/**job_name**/**job_name**.restart) to use as the initial configuration, resume from there, and continue appending to the existing log files, thereby effectively continuing a previous simulation run.  
Example setting: `"simulation_clear": 0` for continuation, or `"simulation_clear": 1` for new start

* **export_nth (integer)**: Export a dump snapshot every this many cascade iterations. The snapshot will be exported as file **scratch_dir**/**job_name**/**job_name**.\*.dump", where "\*" refers to the cascade iteration. The approximate dose in units of dpa can be calculated by the prduct of the cascade iteration and **incrementdpa**. It can also be obtained from the log file, where cascade iteration and dose are listed. No dump snapshots are exported if this value is 0.  
Example setting: `"export_nth": 5`

### Relaxation settings

* **boxstress (Python dictionary)**: External stress constraints (in GPa) acting on the simulation box. If **temperature** = 0, then the stress is maintained by the method of conjugate gradients after each cascade iteration. If **temperature** > 0.0, then the stress is maintained at all times with a Nose-Hoover barostat. The stress components are represented in LAMMPS format, with the labels "x", "y", "z", "xy", "xz", "yz". If shear components are entered, the simulation box will changed to become triclinic.
Example setting: "boxstress": `{"x": 1.0, "xy": -0.2}` for externally applied stresses, `{}` for fixed displacement conditions, `{"x": 0, "y": 0, "z": 0, "xy": 0, "xz": 0, "yz": 0}` for completely free relaxation  

* **runCG (0 or 1)**: Flag whether system is to be relaxed to a local energy minimum after each cascade iteration. If 1, then after completion of a cascade iteration, the atomic velocities are zeroed and the atomic coordinates relaxed using the method of conjugate gradients. Afterwards, depending on the stress constraints on the simulation box (see **boxstress**), another relaxation step may be performed, this time also relaxing box dimensions to reach the given stress constraints. This flag should be 0 if a finite temperature run is performed (**temperature** > 0)!  
Example setting: `"runCG": 0` for no CG relaxation (finite temperature run), or `"runCG": 1` (athermal run)

* **max_steps (integer)**: Maximum number of conjugate gradient relaxation steps. Some stress constraints may not easily converge. This is to avoid getting stuck. If you do, you may have to play with the relaxation tolerances in the ezcascade.py script.  
Example setting: `"max_steps": 500000`

* **etol (string)**: Relative energy convergence criterion for conjugate gradient relaxation.  
Example setting: `"etol": "1e-12"`

### Recoil spectrum settings

* **PKAfile (string)**: Path to file (relative to **sim_dir**) containing a set of recoil energies (in eV) representative of the irradiation. Recoil energies for ion irradiation of a given material can, for example, be exported from SRIM's COLLISIONS.txt file. For monoenergetic recoils, the file can contain a single line with the specified recoil energy. Cascade recoil energies are randomly drawn (with replacement) from the entries in this file until the specified dose increment (**incrementdpa**) is reached.  
Example setting: `"PKAfile": "./pkafiles/100.0eV.pka"`

* **PKAmin (float)**: Minimum recoil energy (in eV) to accept. Any drawn recoil energy below this value will be discarded. Typical choices for this value may be the materials-dependent minimum displacement threshold energy. This is used to avoid simulating sub-threshold damage events, which are far more common than damage-generating events, especially so for ion irradiation. If sub-threshold events are of interest, be aware that the notion of dose in dpa is not particularly well defined for very low displacement energies. The reported dose in dpa may not reflect a genuine quantity of interest, as here we compute it using the NRT formula *without* the typical cutoff at the displacement threshold energy.    
Example setting: `"PKAmin": 50.0` 

* **PKAmax (float)**: Maximum recoil energy (in eV) to consider. Any drawn recoil energy above this value will be discarded. This is used to avoid simulating the very rare but highly energetic MeV+ cascades that do not fit into the simulation box. Typical choices for this value may be the materials-dependent cascade fragmentation energy.  
Example setting: `"PKAmax": 100000.00` 

* **edavg (float)**: Average displacement threshold energy (in eV) for computing the NRT dose. This value should be adjusted depending on the material.  
Example setting: `"edavg": 90.0`

### Electronic stopping model

* **stoppingfile (string)**: Path to file (relative to **sim_dir**) containing the electronic stopping table for LAMMPS `fix electron/stopping` command. These can be generated from SRIM's stopping tables using the `make_stopping_table.py` script.  
Example setting: `"stoppingfile": "./stoppingfiles/W-W.dat"` 

* **electronic_stopping_threshold (float)**: Minimum kinetic energy (in eV) above which electronic stopping is applied. 
Example setting: `"electronic_stopping_threshold": 10.0`

### Irradiation dose settings

* **maxdpa (float)**: Maximum dose (in dpa) up to which the simulation is propagated to. Cascade iterations are repeated until the specified dose is reached. If the simulation terminates before the dose is reached, the simulation can be started again to continue from its most recent snapshot (make sure you set `"simulation_clear": 0` to prevent starting a fresh run!)  
Example setting: `"maxdpa": 1.0` 

* **incrementdpa (float)**: Target dose increment (in dpa) per cascade iteration. In each cascade iteration, recoil energies are randomly drawn from the recoil energy file (see **PKAfile**) until the specified dose increment is reached, within a tolerance of ±20%. The tolerance increases by ±10% each time the specified dose increment could not be reached within its tolerance (resetting back to 20% for each new cascade iteration). The recoil energies are then applied to random atoms in the system, spaced apart sufficiently far for their heatspikes not to overlap. A too large dose increment will lead to significant heating of the system, while a too small dose increment will require many iteration steps to reach the target dose.  
Example setting: `"incrementdpa": 0.0002`

### Thermostat and Barostat settings

* **temperature (float)**: Thermostat temperature (in Kelvin) at which the simulation is maintained. The thermostat is a Langevin thermostat, acting on atoms with a temperature below **melting_temperature**. This is to avoid applying the damping term, which is essentially an
approximate representation of electron−phonon coupling in the low ionic velocity limit (https://doi.org10.1088/0953-8984/27/14/145401), to atoms that are likely to be in a molten environment (where electronic conductivity should be close to zero) or part of a collision cascade in the ballistic phase (where the high ionic velocity limit should apply).  
Example setting: `"temperature": 300.0` 

* **thermalisation_time (float)**: Thermalisation time (in ps) for the system. If **temperature** > 0.0, then the system will be thermalised before the very first cascade iteration. This time should be long enough to let the system equilibrate.  
Example setting: `"thermalisation_time": 50.0`

* **melting_temperature (float)**: Approximate melting temperature (in Kelvin) of the material. Atoms with temperature above **melting_temperature** are not subjected to the Langevin thermostat. This temperature is also used to estimate the size of the cascade heat spike, which is used to ensure that atomic recoils are not placed too close together.  
Example setting: `"melting_temperature": 2000.0`

* **langevin_damping_time (float)**: Dampening time (in ps) for the Langevin thermostat acting on slow atoms. This number should be chosen to appoximately represent the electron−phonon coupling timescale (https://doi.org10.1088/0953-8984/27/14/145401).  
Example setting: `"langevin_damping_time": 5.0` 

* **barostat_damping_time (float)**: Dampening time (in ps) for the Nose-Hoover thermostat. In thermal simulations (**temperature** > 0.0), the barostat is used to maintain the simulation box stress constraints.  
Example setting: `"barostat_damping_time": 50.0`

### Cascade iteration completion criteria 

* **maxtemperature (float)**: Maximum system temperature (in Kelvin) before the cascade iteration is permitted to be terminated. This parameter can be used to ensure that the system cools down to a specified maximum temperature before the next cascade iteration. This number should not be lower than **temperature**, otherwise the cascade iteration is unlikely to complete. Set this number to a very large value to strictly progress to the next cascade iteration after a set amount of propagation time (**minruntime**). Only when the cascade propagation time exceeds **minruntime** and the system temperature subceeds **maxtemperature** will the next cascade iteration be initialised.  
Example setting: `"maxtemperature": 10000000.0` 

* **minruntime (float)**: Maximum time (in ps) that each cascade iteration is propagated for. This parameter is used to ensure that each cascade iteration progresses for a set amount of time (with a very minor degree of variability due to the use an adaptive time-step). Only when the cascade propagation time exceeds **minruntime** and the system temperature subceeds **maxtemperature** will the next cascade iteration be initialised.  
Example setting: `"minruntime": 10.0`

### Simulation cell settings

The following settings are used to intialise the single crystal if no initial structure (see **initial**) is supplied. The vectors given in **ix**, **iy** and **iz** should form a right-handed basis set. The simulation box is then spanned by the vectors **nx**\***ix**, **ny**\***iy**, and **nz**\***iz**. If the EAM potential specifies an HCP structure, then an orthogonal simulation cell is built. 

* **nx (float)**: Number of repeats of **ix** lattice vectors.   
Example setting: `"nx": 100` 

* **ny (float)**: Number of repeats of **iy** lattice vectors.  
Example setting: `"ny": 100` 

* **nz (float)**: Number of repeats of **iz** lattice vectors.  
Example setting: `"nz": 100` 

* **ix (3x1 list of floats)**: First lattice vector (lattice units) spanning the simulation box.  
Example setting: `"ix": [1,0,0]` 

* **iy (3x1 list of floats)**: Second lattice vector (lattice units) spanning the simulation box.  
Example setting: `"iy": [0,1,0]` 

* **iz (3x1 list of floats)**: Third lattice vector (lattice units) spanning the simulation box.  
Example setting: `"iz": [0,0,1]`
