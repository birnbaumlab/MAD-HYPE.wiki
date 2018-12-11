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

## Option handling

The options given to the four plotting functions `plot_auroc()`, `plot_repertoire()`, `plot_comparison()`, and `plot_frequency_estimation()` are determined as follows:
  1. General plotting options are taken from `defaults.general_options`.
  1. Any plot-specific options in `defaults.general_options['plot_XXX_options']` override (1), where XXX refers to the plot type.
  1. Any options given as keyword arguments override (1) and (2).
  1. Any options given as the keyword argument `plot_XXX_options` override (1), (2), and (3), where XXX refers to the plot type.

***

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

***

#### All the following functions have the following common set of additional arguments that can be passed in `kwargs`: #
   * `title`: int, font size
     * default: 18
  * `legend`: bool, flag for displaying legend
     * default: True
  * `save`: bool, flag to save figures when generated 
     * default: True
  * `savename`: str, name of file for figure to be saved as
     * default: img_{}.png
  * `ax`: matplotlib.pyplot.axes object or None, where the figure will be plotted. If None is provided, a new matplotlib.pyplot.axes object is generated
     * default: None
  * `fig`: matplotlib.pyplot.figure object or None, where the figure will be plotted. If None is provided, a new matplotlib.pyplot.axes object is generated 
     * default: None
  * `figsize`: tuple of ints, height by width 
     * default: (8,7)

***

### `madhype.postprocessing.plots.plot_auroc(cresults, **kwargs)`

Creates an auROC curve plot for clones identified during a given analysis at a certain FDR cutoff.

Inputs:
  * `cresults`: a list of dictionaries, representing compiled results from simulated samples.
    * See [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation) for details on how sequencing data should be structured (_Postprocesing Results_).

Additional Options:
  * `fs`: int, font size
     * default: 18
  * `linewidth`: int, width of line trace
     * default: 5
  * `fdr_plot`: float, false detection rate (FDR) cutoff
     * default: 0.01


Outputs:
  * Figure saved under filename defined in **kwargs, defaulting to "img_{}.png"
    * If "{}" characters are included in filename, these characters will be replaced with the lowest integer that does not result in an existing file being overwritten.

***

### `madhype.postprocessing.plots.plot_repertoire(cresults, **kwargs)`

Plots the clones identified in an analysis, arranged by clonal frequency, in a color corresponding to successful identification at an FDR given during post-processing.

Inputs:
  * `cresults`: a list of dictionaries, representing compiled results from simulated samples.
    * See [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation) for details on how sequencing data should be structured (_Postprocesing Results_).
  * `**kwargs`:
    * All key-value pairs of `defaults.madhype_options` can be included here to alter their default values. A full description of these options is listed below under "Additional Options".

Additional Options:
  * `fs`: int, font size
     * default: 18
  * `linewidth`: int, width of line trace
     * default: 5
  * `pos_color`: str or tuple, name of matplotlib.colors or RGB tuple, used for plotting clones successfully identified at FDR cutoff
     * default: 'black'
  * `neg_color`: str or tuple, name of matplotlib.colors or RGB tuple, used for plotting clones not successfully identified at FDR cutoff
     * default: 'white'

Outputs:
  * Figure saved under filename defined in **kwargs, defaulting to "img_{}.png"
    * If "{}" characters are included in filename, these characters will be replaced with the lowest integer that does not result in an existing file being overwritten.

***

### `madhype.postprocessing.plots.plot_comparison(cresults, **kwargs)`

Compares two analyses and plots clones by frequency, with colors corresponding to which method succeeded.

Inputs:
  * `cresults`: a list of dictionaries, representing compiled results from simulated samples.
    * See [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation) for details on how sequencing data should be structured (_Postprocesing Results_).
  * `**kwargs`:
    * All key-value pairs of `defaults.madhype_options` can be included here to alter their default values. A full description of these options is listed below under "Additional Options".

Additional Options:
  * `pos_color`: str or tuple, name of matplotlib.colors or RGB tuple, used for plotting clones in which both analyses successfully identify at FDR cutoff
     * default: 'black'
  * `mixed1_color`: str or tuple, name of matplotlib.colors or RGB tuple, used for plotting clones in which only the first listed analysis successfully identifies at FDR cutoff
     * default: 'green'
  * `mixed2_color`: str or tuple, name of matplotlib.colors or RGB tuple, used for plotting clones in which only the second listed analysis successfully identifies at FDR cutoff
     * default: '#FFD870'
  * `neg_color`: str or tuple, name of matplotlib.colors or RGB tuple, used for plotting clones in which neither analysis successfully identifies at FDR cutoff
     * default: 'white'
  * `analysis`: float, false detection rate (FDR) cutoff
     * default: ('MAD-HYPE','ALPHABETR')

Outputs:
  * Figure saved under filename defined in **kwargs, defaulting to "img_{}.png"
    * If "{}" characters are included in filename, these characters will be replaced with the lowest integer that does not result in an existing file being overwritten.

***

### `madhype.postprocessing.plots.plot_frequency_estimation(cresults, **kwargs)`

Plots predicted clonal frequencies with true simulated values, marking clones that were not successfully identified under a certain FDR cutoff.

Inputs:
  * `cresults`: a list of dictionaries, representing compiled results from simulated samples.
    * See [Data Representation](https://github.com/OhEvolve/MAD-HYPE/wiki/Data-Representation) for details on how sequencing data should be structured (_Postprocesing Results_).
  * `**kwargs`:
    * All key-value pairs of `defaults.madhype_options` can be included here to alter their default values. A full description of these options is listed below under "Additional Options".

Additional Options:
  * `fs`: int, font size
     * default: 18
  * `linewidth`: int, width of line trace
     * default: 3
  * `colorbar`: bool, flag for colorbar display
     * default: True
  * `xlim`: tuple of floats or False, specify plot xlim boundaries or allow auto-adjust
     * default: False
  * `ylim`: tuple of floats or False, specify plot ylim boundaries or allow auto-adjust
     * default: False

Outputs:
  * Figure saved under filename defined in **kwargs, defaulting to "img_{}.png"
    * If "{}" characters are included in filename, these characters will be replaced with the lowest integer that does not result in an existing file being overwritten.

***