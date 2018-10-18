# package `madhype.simulation`

## Modules

  * `cell_generator`: functionality for generating T cell populations
  * `data_generator`: functionality for generating sequencing data from a given T cell population

## Functions

  * `generate_cells(seed = None, **kwargs)`: generates a population of T cells
  * `generate_data(cells, cell_frequencies, seed = None, **kwargs)`: generates sequencing data from the given T cell population information

### `generate_cells(seed = None, **kwargs)`

The function `generate_cells()` generates a population of T cells, as defined by their &alpha; and &beta; chains, from the given parameters. Cell frequencies for each T cell are also assigned based on cell frequency distribution parameters.

See [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation) for a full description of how cells are represented internally in MAD-HYPE.

In addition, cell frequencies are returned as a list of floats summing to approximately 1.0.

Inputs:
  * `seed = None`: int or `None`
    * optional seed used to generate random numbers during population generation
  * `**kwargs`:
    * Some key-value pairs of `defaults.general_options` can be included here to alter their default values. A full description of these options are listed below under "Additional Options".

Outputs:
  * `cells`: list of cells, in the format described above
  * `cell_frequencies`: list of floats, describing 

Additional Options:
  * `num_cells`: int
    * Specify the size of the generated T cell population. See "Usage Notes" below.
  * `alpha_sharing_probs`: float or list of float
    * If float, then this represents the probability of an &alpha; chain coexisting in two distinct cells with different &beta; chains. The inverse of this value is the probability of the &alpha; chain coexisting with only a single distinct &beta; chain.
    * If list of float, then the `i`th element (0-indexed) is the probability of an &alpha; chain coexisting with `i+1` distinct &beta; chains.
  * `beta_sharing_probs`: float or list of float
    * Analogous to `alpha_sharing_probs`
  * `alpha_dual_prob`: float
    * Specify the probability of a cell containing two &alpha; chains.
  * `beta_dual_prob`: float
    * Specify the probability of a cell containing two &beta; chains.
  * `cell_freq_distro`: 'power-law' or 'constant'
    * If 'constant', all cells have the same frequency (`1./num_cells`).
    * If 'power-law', cells are assigned frequencies from a list of floats following the power-law relation ***TODO***
  * `cell_freq_constant`: float
    * Shape parameter for power-law frequency distribution. See `cell_freq_distro` above.
  * `cell_freq_max`: float
    * Scale parameter for power-law frequency distribution. See `cell_freq_distro` above.

Usage Notes:
  * It is not always possible to generate a cell population of an exact size with the given probabilities of &alpha; and &beta; chain sharing. The particular method used to generate the cell population occasionally produces less than the requested number of cells. In this case, additional non-dual cells with no chain sharing are added as needed to get the requested number of cells.

### `generate_data(cells, cell_frequencies, seed = None, **kwargs)`

This function generates simulated sequencing data given the supplied list of cells and cell frequencies and the specified options. It assumes there are enough copies of each cell in the overall population to ensure that cells are not 'depleted' during well placement (i.e. the probability of a cell being in one well is independent of that cell being in a different well). Data is returned as a dict describing the &alpha; chain and &beta; chain IDs found in each well after sequencing. Additional options allow the user to specify probabilities of certain experimental errors.

Inputs:
  * `cells`: list of cells
    * See [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation) for how cells are represented.
  * `cell_frequencies: list of float
    * Describes the frequency of each cell in the same order as `cells`. Should sum to approximately 1.0.
  * `seed = None`: int or `None`
    * optional seed used to generate random numbers

Outputs:
  * `sequencing_data`: dict
    * See [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation) for a full description of how to structure sequencing data

Additional Options:

MAD-HYPE and ALPHABETR are both able to analyze experiments which contain variable cells per well. We call a set of wells with the same number of cells/well a *partition*, and each experiment may have any number of partitions each with different numbers of cells. An experiment may also have only a single partition, which means that every well was given the same number of cells. Two options are used to describe this experimental setup:
  * `num_wells`: a `tuple` of `int`, containing the number of wells in each partition
  * `cpw`: a `tuple` of `int`, containing the cells/well in each partition
`num_wells` and `cpw` must have the same length. Note that the order of each tuple is important for interpreting sequencing data; simulated sequencing data will use numbers of cells in each well in the order described by each tuple. See [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation) for more details about the interpretation of these options.

Note that these options are given to `simulation.generate_data()` and *not* used by `analysis.madhype.solve()` or `analysis.alphabetr.solve()`. The solver functions use `'num_wells'` and `'cpw'` specified by the sequencing data object (in `data['options']`).

The following options describe parameters for simulating experimental error:
  * `chain_deletion_prob`: float
    * probability of a chain being 'deleted' (i.e. failing to be sequenced)
  * `chain_misplacement_prob`: float
    * probability of a chain being sequenced in the wrong well