# ASSIGNMENT-1-SU2-Installation-and-Initial-CFD-Exploration

This repository documents the setup and initial exploration of the **SU2 (Stanford University Unstructured) CFD solver**.
The objective was to successfully install and compile SU2, explore its tutorial simulations, and understand the basic workflow of running CFD analyses using SU2.

---

## Environment Setup

**Host System**

* Windows 11

**Linux Environment**

* Ubuntu installed through **Windows Subsystem for Linux (WSL)** via Microsoft Store

**Parallel Computing**

* OpenMPI installed for parallel execution of SU2 simulations

**Visualization**

* ParaView (Windows installation) for post-processing CFD results

---

## Cloning SU2 from GitHub

The official SU2 source code was cloned from GitHub.

```bash
git clone https://github.com/su2code/SU2.git
cd SU2
```

The official tutorials repository was also cloned to explore example CFD simulations.

```bash
git clone https://github.com/su2code/Tutorials.git
```

These tutorials provide ready-to-run CFD cases demonstrating various fluid flow problems.

---

## Compiling SU2

SU2 was compiled inside the Ubuntu WSL environment following the official compilation workflow.
Compilation generates the SU2 solver binaries which allow execution of CFD simulations directly from the terminal.

After successful compilation, the solver commands such as:

```
SU2_CFD
SU2_SOL
```

became available for running simulations.

---

## Running Tutorial Cases

Several tutorial cases from the SU2 Tutorials repository were explored to understand the solver workflow.

Example execution:

```bash
cd SU2/Tutorials
mpirun -np 1 SU2_CFD config.cfg
```

During execution, the solver performs iterative numerical computations to obtain the converged flow solution.

Typical solver output includes:

* Residual convergence history
* Flow solution data
* Restart files for continuing simulations
* Visualization files for post-processing

---

## MPI Runtime Issue Encountered

While executing SU2 using MPI, an OpenMPI communication error occurred during solver initialization.

This issue was resolved by exporting the following environment variable:

```bash
export OMPI_MCA_osc=pt2pt
```

After applying this fix, the solver ran successfully.

---

## Post-Processing and Visualization

Simulation results were visualized using **ParaView**.

The SU2 solver generates `.vtu` files containing flow field data which can be directly opened in ParaView.

Key quantities visualized include:

* Pressure distribution
* Velocity fields
* Computational mesh

These visualizations help interpret the physical behavior of the simulated fluid flow.

---

## Understanding the SU2 Workflow

Through this setup and tutorial exploration, the core CFD workflow in SU2 can be summarized as:

```
Mesh → Configuration File → SU2 Solver → Output Data → Visualization
```

### Input Files

* `config.cfg`
  Defines solver parameters, boundary conditions, and numerical settings.

* Mesh files
  Describe the computational domain and discretization.

### Output Files

* `history.csv`
  Residual convergence history of the simulation.

* `solution_flow.vtu`
  Flow field data used for visualization.

* `restart_flow.dat`
  Allows restarting simulations from previous states.

---

## Summary

The following tasks were completed:

* Installed Ubuntu using WSL through Microsoft Store
* Cloned SU2 and Tutorials repositories from GitHub
* Compiled SU2 inside the Ubuntu environment
* Executed tutorial CFD simulations
* Resolved MPI runtime errors
* Visualized simulation outputs using ParaView

This setup establishes a working SU2 environment for further CFD experimentation and research.

---

## References

SU2 Official Repository
https://github.com/su2code/SU2

SU2 Tutorials Repository
https://github.com/su2code/Tutorials

SU2 Documentation
https://su2code.github.io/
