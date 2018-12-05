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

Outputs:
  * `cresults`: a list of dictionaries, representing compiled results from simulated samples.
    * See [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation) for details on how sequencing data should be structured (_Postprocesing Results_).

## All the following arguments 

### `madhype.postprocessing.plots.plot_auroc(cresults, **kwargs)`

Creates an auROC curve plot for submitted data.

Inputs:
  * `cresults`: a list of dictionaries, representing compiled results from simulated samples.
    * See [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation) for details on how sequencing data should be structured (_Postprocesing Results_).

Additional Options:
  * `fs`: int, font size
     * default: 18
  * `linewidth`: int, width of line trace
     * default: 5
  * `figsize`: tuple of ints, height by width 
     * default: (8,7)
Outputs:
  * Figure saved under filename defined in **kwargs, defaulting to "img_{}.png"
    * If "{}" characters are included in filename, these characters will be replaced with the lowest integer that does not result in an existing file being overwritten.


Additional Options:
  * `threshold`: float

### `madhype.postprocessing.plots.plot_repertoire(cresults, **kwargs)`

Creates an auROC curve plot for submitted data.

Inputs:
  * `cresults`: a list of dictionaries, representing compiled results from simulated samples.
    * See [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation) for details on how sequencing data should be structured (_Postprocesing Results_).
  * `**kwargs`:
    * All key-value pairs of `defaults.madhype_options` can be included here to alter their default values. A full description of these options is listed below under "Additional Options".



### `madhype.postprocessing.plots.plot_comparison(cresults, **kwargs)`

Creates an auROC curve plot for submitted data.

Inputs:
  * `cresults`: a list of dictionaries, representing compiled results from simulated samples.
    * See [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation) for details on how sequencing data should be structured (_Postprocesing Results_).
  * `**kwargs`:
    * All key-value pairs of `defaults.madhype_options` can be included here to alter their default values. A full description of these options is listed below under "Additional Options".



### `madhype.postprocessing.plots.plot_frequency_estimation(cresults, **kwargs)`

Creates an auROC curve plot for submitted data.

Inputs:
  * `cresults`: a list of dictionaries, representing compiled results from simulated samples.
    * See [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation) for details on how sequencing data should be structured (_Postprocesing Results_).
  * `**kwargs`:
    * All key-value pairs of `defaults.madhype_options` can be included here to alter their default values. A full description of these options is listed below under "Additional Options".
