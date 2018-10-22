# package `madhype.postprocessing`

## Modules
  * `postprocessing`: MAD-HYPE analysis code
  * `plots`: ALPHABETR analysis code

## Functions
  * `madhype.postprocessing.plots.plot_auroc(cresults, **kwargs)`: displays matches in auROC plot
  * `madhype.postprocessing.plots.plot_repertoire(cresults, **kwargs)`: displays repertoire coverage by frequency
  * `madhype.postprocessing.plots.plot_comparison(cresults, **kwargs)`: compares two analyses of same data on single repertoire plot
  * `madhype.postprocessing.plots.plot_frequency_estimation(cresults, **kwargs)`: displays comparison of predicted and actual clonal frequencies



### `madhype.postprocessing.plots.plot_auroc(cresults, **kwargs)`

Creates an auROC curve plot for submitted data.

Inputs:
  * `cresults`: sequencing data
    * See [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation) for details on how sequencing data should be structured.
  * `**kwargs`:
    * All key-value pairs of `defaults.madhype_options` can be included here to alter their default values. A full description of these options is listed below under "Additional Options".