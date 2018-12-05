# Input Data Representation

## Sequencing Data

Sequencing data is represented as a `dict` that must, at a minimum, have the following key-value pairs:
  * `'well_data'`: a `dict` with key-value pairs:
    * `'A'`: a list of `N` lists, where `N` is the number of wells and each inner list contains an ID for each &alpha; chain sequenced in that well
    * `'B'`: a list of `N` lists, where each inner list contains an ID for each &beta; chain sequenced in that well
  * `'options'`: a `dict` with options used to generate the sequencing data. Required key-value pairs are:
    * `'num_wells'`: a tuple of the number of wells in each partition; for example, if all wells have the same number of cells (i.e. 1 partition), this should be a 1-tuple with the total number of wells. If only a single partition is used, an `int` may be given.
    * `'cpw'`: a tuple of the number of cells per well in each partition. Its length should match that of `data['options']['num_wells']`. If only a single partition is used, an `int` may be given.
  * `'cells'` (optional): a list of cell data
    * Each list item is a list `[cell, frequency]`, where `cell` is in the format described below in "Cell Representation" and `frequency` is a `float` between 0 and 1.
    * If included, this is used by some post-processing scripts to compute performance of the analysis, such as the number of correct and incorrect predicted chain pairs and the fraction of true chain pairs that were predicted.
  * `'pairs'` (optional): a list in the same format as `'cells'` (above), except containing chain pairs in tuples of the form `((alpha_id,), (beta_id,))`, rather than cells
    * This should be included if `'cells'` (above) is included.

Note that the &alpha; and &beta; chain IDs may be any hashable object (e.g. int, string). Overlap is allowed between &alpha; chain IDs and &beta; chain IDs.

### Variable cells per well

MAD-HYPE and ALPHABETR are both able to analyze experiments which contain variable cells per well. We call a set of wells with the same number of cells/well a *partition*, and each experiment may have any number of partitions each with different numbers of cells/well. An experiment may also have only a single partition, which means that every well was given the same number of cells. To describe this setup, both `data['options']['num_wells']` and `data['options']['cpw']` are tuples describing the number of wells and number of cells/well in each partition.

`data['options']['num_wells']` and `data['options']['cpw']` must have the same length. Additionally, the order of num_wells and cpw are not commutative; that is, if num_wells = (36,60) and cpw = (100,1000), the first 36 elements of well_data['A'] and well_data['B'] will be analyzed as though there are 100 cells/well, and the subsequent 60 elements will be analyzed under 1000 cells/well.

## Cells

Cells are represented as 2-tuples, where the first element is a tuple of &alpha; chain IDs and the second a tuple of &beta; chain IDs. For example, a cell with a single &alpha; chain (ID='a1') and a single &beta; chain (ID='b1') would be represented as:

` (('a1',), ('b1',)) `

A dual T cell with two &alpha; chains and a single &beta; chain might be represented as:

` (('a1','a2'), ('b1',)) `

Note that chain IDs may be any hashable object. All chain IDs produced by `generate_cells()` are `int`s, but when creating cell populations manually it may be convenient to use `string` chain IDs (for example, corresponding to the chain's DNA sequence).

# Output Data Representation

## Analysis Results

Analysis results are returned when applying either MAD-HYPE or ALPHABETR to sequencing data. Results are returned as a `list` of `tuple` elements, structured as:

`[(cell_0, score_0, freqs_0), (cell_1, score_1, freqs_1), ...]`

where
  * `cell_n` is the representation of the `n`th cell returned by the solver (see [Cells](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation#cells) above)
  * `score_n` is a `float` indicating the `n`th cell's score (as defined by the solver)
  * `freqs_n` is a `dict` indicating the cell frequencies estimated as part of analysis
    * `'ij'`: the estimated frequency of clones containing both this cell's &alpha; and &beta; chains
    * `'i'`: the estimated frequency of clones containing the cell's &alpha; chain but not its &beta; chain (ALPHABETR returns frequency of 0.0)
    * `'j'`: the estimated frequency of clones containing the cell's &beta; chain but not its &alpha; chain (ALPHABETR returns frequency of 0.0)

Elements of the list are not in any particular order, and must be sorted to identify top-scoring clones.

## Postprocessing Results

The result of running `madhype.simulate_run()` or `madhype.run()` is a `list` describing the result of running each solver, as well as any additional statistics, if computed. The elements of the results list are in the same order as the `solvers` and `solver_options` arguments given to `simulate_run()` or `run()`.

Each element of the `list` is a `dict`, which always contains the following entries:
  * `'raw_results'`: the object returned by the solver (see [Analysis Results](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation#analysis-results) above)

If a list of true cells is supplied in the sequencing data object (via the `'cells'` key) when calling `run()`, then the following additional entries are available. These entries are always available when calling `simulate_run()`:
  * `'positives'`:
  * `'negatives'`:
  * `'total'`:
  * `'frac_repertoire'`:
  * `'freqs'`:
  * `'positive_matched_freqs'`:
  * `'negative_matched_freqs'`:
  * `'non_matched_freqs'`:
  * `'positive_confidence'`:
  * `'pattern'`:
  * `'xy'`:

If no true cells are supplied, and a subject reference in the style of [Howie et al. (2015)](http://stm.sciencemag.org/content/7/301/301ra131.full) is included in the options given to `run()` via the keyword arg `reference` (or in `madhype.defaults.general_options['reference']`), the following additional entries are included:
  * `'positives'`:
  * `'negatives'`:
  * `'neutrals'`:
  * `'total'`:
  * `'pattern'`:
  * `'matches'`:
  * `'x'`:
  * `'y'`:
  * `'options'`: