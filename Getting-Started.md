## Running MAD-HYPE on simulated data
Once installed, MAD-HYPE can be used by importing the package `madhype`. The following script simulates sequencing data for a randomly generated T cell population and analyzes it using both MAD-HYPE and ALPHABETR:

```
## Modified from MAD-HYPE/examples/example1.py

import matplotlib
matplotlib.use('Agg')

# Import MAD-HYPE package
import madhype

# Set up run parameters
solvers = ['madhype', 'alphabetr']
solver_options = [{}, {}] # don't change default parameters

# Set up parameters that apply to all solvers/simulations
general_options = {
        'cpw':(250,),
        'num_wells':(96,)
        }

# Run MAD-HYPE and ALPHABETR
data,results = madhype.simulate_run(solvers, solver_options, **general_options)

# Print out results
for solver, result in zip(solvers, results):
    print "{} Results:".format(solver)
    print "  Total # Cells:", result['total']
    print "  Chain pairs identified:", result['positives']
    print "  Chain pairs not identified:", result['negatives']
```

## Running MAD-HYPE on existing sequencing data
Existing sequencing data can be supplied to MAD-HYPE using `run()`, which takes a parameter `data` followed by the same parameters as `simulate_run()`. `data` must be structured as described in [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation).

Note that the &alpha; and &beta; chain IDs may be any hashable object (e.g. int, string). Overlap is allowed between &alpha; chain IDs and &beta; chain IDs.

The following example script loads sample sequencing data and runs MAD-HYPE on it, using the `run()` function.

```
## MAD-HYPE/examples/example2.py

# Import JSON parser
# This is used to import the sample sequencing data
import json

# Import MAD-HYPE package
import madhype

# Sample sequencing data is stored in JSON format
sequencing_data = json.load(open('sample_seq_data.txt'))

# Set up solver options
solvers = ['madhype'] # only run MAD-HYPE
solver_options = [{}] # use default parameters

# Run solvers
results = madhype.run(sequencing_data, solvers, solver_options)

# Print out results
for solver, result in zip(solvers, results):
    print "{} Results:".format(solver)
    print "  Total # Cells:", result['total']
    print "  Chain pairs identified:", result['positives']
    print "  Chain pairs not identified:", result['negatives']
```

## Using MAD-HYPE to generate simulated cell populations and sequencing data
Under the hood, `simulate_run()` generates a simulated TCR repertoire and simulated sequencing data. The functions used to generate sample cell populations and sequencing data are exposed in the `madhype.simulation` subpackage.

The following example script generates a sample population of 3000 cells. Simulated sequencing data is then generated from this cell population.

```
## MAD-HYPE/examples/example3.py

# Import MAD-HYPE package
import madhype

cells, cell_frequencies = madhype.simulation.generate_cells(num_cells = 3000)

sequencing_data = madhype.simulation.generate_data(cells, cell_frequencies, num_wells = 96, cpw = 100)
```

Further information about setting options for these functions is described on the page [madhype.simulation](https://github.com/OhEvolve/MAD-HYPE/wiki/madhype.simulation).
