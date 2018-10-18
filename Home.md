# About MAD-HYPE

This Python package provides a framework for analyzing multi-well T cell receptor (TCR) sequencing data to extract pairs of co-occurring &alpha; and &beta; chains (i.e. those chain pairs that appear together in a single T cell). Chain pairs are determined through a statistical analysis of the frequency with which each &alpha; and &beta; chain pair appear together in a well, adjusted by the overall frequency of each chain alone. A full description of the methodology used is described in the manuscript (in review). Also provided is a Python implementation of an alternative approach, ALPHABETR (http://github.com/edwardslee/alphabetr), for benchmarking purposes.

MAD-HYPE currently works with Python 2.7+ only. Python 3 implementation may occur in a future release.

# Installation and Setup

See the README for complete installation instructions.

# Repository Structure

The MAD-HYPE repository contains the complete source code and example scripts needed to get started. All source code is found in the `.../madhype/` repository subdirectory. Example scripts are found in the `.../examples/` subdirectory.

## Included Subpackages

MAD-HYPE is structured so that the most commonly used functions are available from the main package. For more controlled usage of MAD-HYPE, three subpackages are made available for direct usage.

[`madhype`](https://github.com/OhEvolve/MAD-HYPE/wiki/madhype): provides functionality for running MAD-HYPE and ALPHABETR on simulated or real experimental data
  * `run()`: analyzes the supplied sequencing data with the specified solvers
  * `simulate_run()`: simulates a T cell population, generates simulated sequencing data from the T cell population, and analyzes the sequencing data with the specified solvers
  * [`simulation`](https://github.com/OhEvolve/MAD-HYPE/wiki/madhype.simulation): provides functions for generating simulated T cell populations and multicell-per-well sequencing data
    * `generate_cells()`: generates a simulated T cell population
    * `generate_data()`: generates sequencing data from a supplied T cell population
  * [`analysis`](https://github.com/OhEvolve/MAD-HYPE/wiki/madhype.analysis): provides functions and modules for analyzing sequencing data using the MAD-HYPE or ALPHABETR methods
    * `madhype_solve()`: analyzes the given sequencing data using MAD-HYPE
    * `alphabetr_solve()`: analyzes the given sequencing data using ALPHABETR
  * [`postprocessing`](https://github.com/OhEvolve/MAD-HYPE/wiki/madhype.postprocessing): provides functions for analyzing the results of applying MAD-HYPE and ALPHABETR
    * TODO: describe available postprocessing functions
  * [`defaults.py`](https://github.com/OhEvolve/MAD-HYPE/wiki/madhype.defaults): specifies default options for running MAD-HYPE and ALPHABETR

## Run-time Options

The values in the module `defaults` specify default values for parameters used when calling `simulate_run()`, `run()`, the individual solvers `analysis.madhype_solve()` and `analysis.alphabetr_solve()`, and the simulation code in the `simulation` subpackage. *These values must be changed prior to installation in order to change the default behavior of MAD-HYPE.*

A description of each parameter and instructions for changing their values at run-time is provided [here](https://github.com/OhEvolve/MAD-HYPE/wiki/madhype.defaults).

# Acknowledgements

MAD-HYPE developed from the final project of the course 20.440 (Biological Networks) at MIT. This project would not have been possible without the advice and guidance of:
* Paul Blainey
* Mike Yaffe
* Michael Birnbaum
* Mark Bathe

# Authors

Patrick V. Holec, Joseph Berleant
