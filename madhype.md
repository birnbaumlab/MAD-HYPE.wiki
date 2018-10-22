# package `madhype`

This package provides basic functionality for running MAD-HYPE and ALPHABETR on simulated and real experimental data.

## Subpackages
  * `simulation`: provides functions for generating simulated T cell populations and multicell-per-well sequencing data
  * `analysis`: provides functions and modules for analyzing sequencing data using the MAD-HYPE or ALPHABETR methods
  * `postprocessing`: provides functions for analyzing the results of applying MAD-HYPE and ALPHABETR

## Modules
  * `defaults`: specifies default options for running MAD-HYPE and ALPHABETR

## Functions
  * `run(data, solvers, solver_options, **kwargs)`: analyzes the supplied sequencing data with the specified solvers
  * `simulate_run(solvers, solver_options, **kwargs)`: simulates a T cell population, generates simulated sequencing data from the T cell population, and analyzes the sequencing data with the specified solvers
  * `madhype_solve(data, **kwargs)`: analyzes the given data with the MAD-HYPE method
    * Note: this convenience function is equivalent to calling `analysis.madhype.solve()`.
  * `alphabetr_solve(data, **kwargs)`: analyzes the given data with the ALPHABETR method
    * Note: this convenience function is equivalent to calling `analysis.alphabetr.solve()`.

### `simulate_run(solvers, solver_options, **kwargs)`

The `simulate_run()` function is the simplest way to get started with MAD-HYPE. This function generates a simulated T cell population and simulated sequencing data based on this T cell population, and then runs the specified solvers on the sequencing data.

Inputs:
  * `solvers`: list of string (either `'madhype'` or `'alphabetr'`)
    * Each list entry corresponds to running either MAD-HYPE (`'madhype'`) or ALPHABETR (`'alphabetr'`) on the simulated sequencing data. `'madhype'` or `'alphabetr'` may be included multiple times in the list in order to run analysis multiple times with different settings.
  * `solver_options`: list of dict
    * Each dict contains parameters for the solver specified by the corresponding entry in `solvers`. The parameters available for MAD-HYPE and ALPHABETR are listed in `defaults.madhype_options` and `defaults.alphabetr_options`, respectively. Parameters not specified here will be set to their default values in `defaults`.
  * `**kwargs`:
    * Each key-value pair of `defaults.general_options` can be included here to change the value of any setting from its default value. See [madhype.defaults](https://github.com/OhEvolve/MAD-HYPE/wiki/madhype.defaults) for a full list of available options.

Output (returns `(data, results)`):
  * `data`:
    * The simulated sequencing data set generated and given to the solvers. Structured as described in [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation)
  * `results`:
    * A list of dict with the results of running each solver, processed by the chosen post-processing step (see [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation#postprocessing-results)).

### `run(data, solvers, solver_options, **kwargs)`

The `run()` function allows the user to run either MAD-HYPE or ALPHABETR on an existing sequencing data set. This data set must be structured as described on [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation).

Inputs:
  * `data`: a sequencing data set, structured as described above
  * `solvers`: Same as `simulate_run()`
  * `solver_options`: Same as `simulate_run()`
  * `**kwargs`: Same as `simulate_run()`

Output:
  * `results`:
    * A list of dict with the results of running each solver, processed by the chosen post-processing step (see [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation#postprocessing-results)).

### General and solver-specific options

See [madhype.defaults](https://github.com/OhEvolve/MAD-HYPE/wiki/madhype.defaults) for a full list of the options available to the MAD-HYPE and ALPHABETR solvers, as well as the MAD-HYPE convenience functions.
