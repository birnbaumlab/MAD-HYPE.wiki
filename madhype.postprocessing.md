# package `madhype.postprocessing`

## Modules
  * `postprocessing`: integrates analytic results and simulated data to generate quantitative metrics of performance
  * `plots`: uses compiled results from post-processing analysis to produce figures to represent analytical performance

## Functions
  * `madhype.postprocessing.postprocessing.analyze_results(results, data, **kwargs)`: takes results from analysis and builds metrics for performance using corresponding sequencing data
  * `madhype.postprocessing.plots.plot_auroc(cresults, **kwargs)`: displays matches in auROC plot
  * `madhype.postprocessing.plots.plot_repertoire(cresults, **kwargs)`: displays repertoire coverage by frequency
  * `madhype.postprocessing.plots.plot_comparison(cresults, **kwargs)`: compares two analyses of same data on single repertoire plot
  * `madhype.postprocessing.plots.plot_frequency_estimation(cresults, **kwargs)`: displays comparison of predicted and actual clonal frequencies



### `madhype.postprocessing.postprocessing.analyze_results(results, data, **kwargs)`

Integrates analytical results and sequencing data to create list of dictionaries containing various metrics of performance.

Inputs:
  * `results`: list
    * a list of tuples in the format `(cell, cell_score, cell_frequency)` where
      * `cell` is in the format described in [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation).
      * `cell_score` is the fraction of iterations predicting this chain pair; higher `cell_score` indicates higher confidence in this cell.
      * `cell_frequency` is a dict in the same format as for `madhype_solve()`
        * Note that ALPHABETR does not attempt to estimate frequencies of the &alpha; or &beta; chain alone, so 'i' and 'j' map to 0.0.
  * `data`: sequencing data
    * See [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation) for details on how sequencing data should be structured.
  * `**kwargs`:
    * All key-value pairs of `defaults.madhype_options` can be included here to alter their default values. A full description of these options is listed below under "Additional Options".


### `madhype.postprocessing.plots.plot_auroc(cresults, **kwargs)`

Creates an auROC curve plot for submitted data.

Inputs:
  * `cresults`: a list, representing compiled results, matching the form of the postprocessing results function.
    * See [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation) for details on how sequencing data should be structured.
  * `**kwargs`:
    * All key-value pairs of `defaults.madhype_options` can be included here to alter their default values. A full description of these options is listed below under "Additional Options".