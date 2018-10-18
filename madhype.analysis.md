# package `madhype.analysis`

## Modules
  * `madhype`: MAD-HYPE analysis code
  * `alphabetr`: ALPHABETR analysis code

## Functions
  * `madhype_solve(data, **kwargs)`: analyzes the given sequencing data with MAD-HYPE
  * `alphabetr_solve(data, **kwargs)`: analyzes the given sequencing data with ALPHABETR

### `madhype_solve(data, **kwargs)`

This function analyzes `data` using the MAD-HYPE method. `data` must be structured as described in [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation).

Inputs:
  * `data`: sequencing data
    * See [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation) for details on how sequencing data should be structured.
  * `**kwargs`:
    * All key-value pairs of `defaults.madhype_options` can be included here to alter their default values. A full description of these options is listed below under "Additional Options".

Outputs:
  * `results`: list
    * a list of tuples in the format `(cell, cell_probability, cell_frequency)` where
      * `cell` is in the format described in [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation).
      * `cell_probability` is a float describing the probability of the chain pair being correct.
      * `cell_frequency` is a dict mapping keys 'i', 'j', and 'ij' to floats describing the estimated frequencies of cells with only the &alpha; chain, only the &beta; chain, and both chains.

Additional Options:
  * `threshold`: float
    * Probability threshold for accepting a chain pair. Chain pairs with a lower probability than this value are not included in the final `results` list.
  * `fdr`: float
    * False detection rate (FDR) threshold for filtering chain pairs.
  * `prior_alpha`: float
    * Constant for the power-law cell frequency distribution ***TODO ADD FORMULA***
  * `prior_match`: float
    * Prior probability for a random &alpha; and &beta; pair to be a true chain pair. ***TODO CHECK THIS IS CORRECT***
  * `silent`: boolean
    * Suppress output to stdout during analysis.

### `alphabetr_solve(data, **kwargs)`

This function analyzes `data` using the ALPHABETR method. `data` must be structured as described in [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation).

Inputs:
  * `data`: sequencing data
    * Same as for `madhype_solve()`.
  * `**kwargs`:
    * All key-value pairs of `defaults.madhype_options` can be included here to alter their default values. A full description of these options is listed below under "Additional Options".
 
Outputs:
  * `results`: list
    * a list of tuples in the format `(cell, cell_score, cell_frequency)` where
      * `cell` is in the format described in [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation).
      * `cell_score` is the fraction of iterations predicting this chain pair; higher `cell_score` indicates higher confidence in this cell.
      * `cell_frequency` is a dict in the same format as for `madhype_solve()`
        * Note that ALPHABETR does not attempt to estimate frequencies of the &alpha; or &beta; chain alone, so 'i' and 'j' map to 0.0.

Additional Options:
  * `iters`: int
    * Number of well subsamples to repeat ALPHABETR on
  * `pair_threshold`: float
    * Cutoff for returning a chain pair in the `results` list. Chain pairs with a `cell_score` below this threshold are not included.
  * `silent`: boolean
    * Suppress output to stdout during analysis.