# ezcra.py

LAMMPS Python script for simulating high-dose irradiation damage via the Creation Relaxation Algorithm (CRA)

Full details of the method are available at:
* Microscopic structure of a heavily irradiated material (2020): [10.1103/PhysRevMaterials.4.023605](https://doi.org/10.1103/PhysRevMaterials.4.023605)

Example applications are listed below:
* Lattice strains in tungsten (2020): [10.1103/PhysRevLett.125.225503](https://doi.org/10.1103/PhysRevLett.125.225503)
* Dislocation density transient in Zirconium (2020): [10.1016/j.ijplas.2023.103590](https://doi.org/10.1016/j.ijplas.2023.103590)

## Features

The `ezcra.py` script drives the [LAMMPS Molecular Dynamics Simulator](https://github.com/lammps/lammps) to simulate the evolution of microstructure under the influence of irradiation, simulated with the Creation Relaxation Algorithm (CRA). In CRA, radiation damage is simulated by displacing randomly chosen atoms to random locations in the system, thereby generating Frenkel pairs. After displacing the atoms, the system is relaxed using the method of conjugate gradients. 

This method is about 50 times faster than collision cascades, allowing for a rapid qualitative exploration of high-dose radiation effects. In this method, Frenkel pairs are directly generated without any cascade heat spike or other thermal annealing effect. The resultant microstructures are therefore particularly dense in defects in manner comparable to irradiation with very low recoil energies (c.f. 2% vacancy content in CRA vs. 0.3% vacancy content with 10keV recoils in tungsten vs. 1% vacancy content with 100eV recoils in tungsten, [see this work](https://doi.org/10.1038/s41598-022-27087-w)).

This script supports the simulation of single element materials and alloys, starting from the pristine crystal or a supplied structure, under displacement or stress constraints. The script enables simulation of large-scale high-dose microstructures through initialisation of multiple displacement events per creation-relaxation iteration, with each iteration propagating the dose by a fixed dose increment. 

We avoid inserting atoms too close to each other, thereby avoiding spurious correlated events.

The script writes regular log and restart files from which the simulation can be restarted simply by executing it again. The `json/*.json` files contains materials parameters, simulation settings, and paths to important files and directories, such as the EAM potential file and the scratch directory. Update the paths as appropriate for your system. The `json` file acts as the input file for the simulation, enabling the running of multiple similar simulations without having to manually edit the Python script.

## Running the code

To start an example CRA simulation in tungsten from the terminal, first ensure that a tungsten EAM potential is available, for example taken from the [NIST Interatomic Potentials repository](https://www.ctcms.nist.gov/potentials/). The following example requires the `FeNiCr_ArturV3.eam` potential by [Béland et al. (2017)](https://doi.org/10.1016/j.cpc.2017.05.001) (rename `FeNiCr_ArturV3.eam` to `FeNiCr_ArturV3.eam.alloy` so that the potential type is correctly determined). Then run the script as follows:

```
mpirun -n 8 python3 ezcra.py json/NiFeCr_cra.json
```

As the simulation runs, some output is written to a logfile at `log/NiFeCr_cra.log` (iteration, dose, pxx, pyy, ..., lx, ly, lz). Additionally, dump files are written every few iterations to the scratch directory. When the `simulation_clear` flag is set to zero in `json/NiFeCr_cra.json`, the simulation can be stopped and restarted from the last snapshot. Otherwise, the dump and log files are deleted if the simulation is restarted, leading to a new clean simulation. The dose is reported in units of canonical dpa (cdpa).

Job submission files for CRA simulations follow the same principle as for cascade simulations, see the `jobs/example_tungsten.job` script.

## Important files and files created during the run

Below, we list the relevant files involved in the 'example_tungsten' simulation, including files that have been created as part of the run:

```
ezcascades
├── data/
|   ├── NiFeCr_cra.0.dump   # (output) snapshot after system initialisation/relaxation
|   ├── NiFeCr_cra.5.dump   # (output) snapshot after 2nd CRA iteration
|   ├── ...                       
|   └── NiFeCr_cra.restart  # (output) Latest snapshot in restart format for restarting the simulation
├── diag/                      
|   ├── NiFeCr_cra.out      # (output) Batch job output file, contains LAMMPS and slurm output
|   └── NiFeCr_cra.err      # (output) Batch job  error file, contains LAMMPS and slurm errors
├── jobs/                       
|   └── ...                 # (script) Batch job submission scripts
├── json/                       
|   └── NiFeCr_cra.json     # (input) Simulation input script, contains file paths and simulation settings
├── log/                        
|   ├── NiFeCr_cra.log      # (output) Log file, contains iteration, dose (cdpa), energy, pressure, etc., data for each iteration
└── ezcra.py                # (script) Python script for running creation relaxation algorithm simulations
```

Note that the diagnostic files `diag/NiFeCr_cra.out` and `diag/NiFeCr_cra.err` are only generated if the simulation is submitted as a batch job. In that case, the terminal output and error messages generated when running the script are forwarded to these files.

## Input files

### JSON simulation input file

The input file currently supports the following flags:

### Paths

* **job_name (string)**: Name of this simulation. This is used as the prefix for exported data and log files, as well as the name of the directory containing exported snapshots in the scratch directory. This should be a unique name for every simulation in a given simulation and scratch directory, otherwise data will be overwritten.  
Example value: `"job_name": "example_tungsten"`

* **potential_path (string, mandatory)**: Path to directory containing the interatomic potential file. Useful when the potentials are stored in a central directory on your system.  
Example setting: `"potential_path": "~/Simulations/EAMPotentials/"`

* **potential (string)**: File name of the interatomic potential to be used for this simualation. The potential file should be contained in the **potential_path** directory.
Example setting: `"potential": "FeNiCr_ArturV3.eam.alloy"`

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

* **export_nth (integer)**: Export a dump snapshot every this many CRA iterations. The snapshot will be exported as file **scratch_dir**/**job_name**/**job_name**.\*.dump", where "\*" refers to the CRA iteration. The approximate dose in units of dpa can be calculated by the product of the CRA iteration and **incrementdpa**. It can also be obtained from the log file, where CRA iteration and dose are listed. No dump snapshots are exported if this value is 0.  
Example setting: `"export_nth": 5`

### Relaxation settings

* **boxstress (Python dictionary)**: External stress constraints (in GPa) acting on the simulation box. The stress is maintained by the method of conjugate gradients after each CRA iteration. The stress components are represented in LAMMPS format, with the labels "x", "y", "z", "xy", "xz", "yz". If shear components are entered, the simulation box will changed to become triclinic.
Example setting: "boxstress": `{"x": 1.0, "xy": -0.2}` for externally applied stresses, `{}` for fixed displacement conditions, `{"x": 0, "y": 0, "z": 0, "xy": 0, "xz": 0, "yz": 0}` for completely free relaxation  

* **max_steps (integer)**: Maximum number of conjugate gradient relaxation steps. Some stress constraints may not easily converge. This is to avoid getting stuck. If you do, you may have to play with the relaxation tolerances in the ezcra.py script.  
Example setting: `"max_steps": 500000`

* **etol (string)**: Relative energy convergence criterion for conjugate gradient relaxation.  
Example setting: `"etol": "1e-12"`

### Irradiation dose settings

* **maxdpa (float)**: Maximum dose (in cdpa) up to which the simulation is propagated to. CRA iterations are repeated until the specified dose is reached. If the simulation terminates before the dose is reached, the simulation can be started again to continue from its most recent snapshot (make sure you set `"simulation_clear": 0` to prevent starting a fresh run!)  
Example setting: `"maxdpa": 1.0` 

* **incrementdpa (float)**: Target dose increment (in cdpa) per CRA iteration. This determines the number of Frenkel pairs generated in each iterations; nominally, it is equal to the number of atoms multiplied by `incrementdpa` and rounded down to the next integer. To generate the Frenkel pairs, random atoms in the system are deleted, and new atoms created at random positions in the crystal. New atoms are generated such that no atoms are closer to one another than the setting given in `exclusion_radius` (in units of Angstrom). This process conserves the abundances of atomic species in the system. A too large dose increment will lead to coarse snapshot resolution and non-linear effects, while a too small dose increment will require many iteration steps to reach the target dose.
Example setting: `"incrementdpa": 0.005`

* **exclusion_radius (float)**: Exclusion distance (in Angstrom) for inserting of new atoms. This value controls how close newly created atoms are allowed to be inserted to other atoms. For a well-stiffened potential, where no discontinuities are present in the pair-potential and electron densities at small distances, this value can be set as zero. Otherwise, consider a small exclusion distance to avoid unexpected behaviour when atoms are placed too close to one another. 
Example setting: `"exclusion_radius": 0.25`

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
