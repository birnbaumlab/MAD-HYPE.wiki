# module `madhype.defaults`

This module lists the options available to the MAD-HYPE and ALPHABETR solver functions, as well as the convenience functions included in this package. Three `dict`s are included:
  * `general_options`: options not specific to either solver, such as settings for simulating sequencing data
    * Sequencing data simulation
      * `'num_wells'` (default: `(96,)`): number of wells in each partition
      * `'cpw'` (default: `(50,)`): number of cells/well in each partition
      * `'chain_misplacement_prob'` (default: `0.0`): probability of a chain being sequenced in the wrong well
      * `'chain_deletion_prob'` (default: `0.1`): probability of a chain failing to be sequenced
    * T cell population simulation
      * `'num_cells'` (default: `1000`): number of cells in population
      * `'alpha_sharing_probs'` (default: `0.0`): list of probabilities for each &alpha; chain to be paired with multiple &beta; chains
      * `'beta_sharing_probs'` (default: `0.0`): list of probabilities for each &beta; chain to be paired with multiple &alpha; chains
      * `'alpha_dual_prob'` (default: `0.0`): probability of a cell having two &alpha; chains
      * `'beta_dual_prob'` (default: `0.0`): probability of a cell having two &beta; chains
      * `'cell_freq_distro'` (default: `'power-law'`): distribution of cell frequencies ('power-law' or 'constant')
      * `'cell_freq_constant'` (default: `1.0`): power-law distribution shape parameter
      * `'cell_freq_max'` (default: `0.01`): power-law distribution scale parameter
    * General postprocessing
      * `'visual'`: (default: True): allows plots to be generated after analysis
      * `'plot_auroc'`: (default: False): allows creation of auROC plot if True or a dictionary of keyword arguments
      * `'plot_repertoire'`: (default: False): allows creation of repertoire coverage plot if True or a dictionary of keyword arguments
      * `'plot_comparison'`: (default: False): allows creation of analysis comparison plot if True or a dictionary of keyword arguments
      * `'plot_frequency_estimation'`: (default: False): allows creation of clonal frequency estimation plot if True or a dictionary of keyword arguments
    * Plotting postprocessing settings
      * `'title'`: (default: True): allows display of title on plot
      * `'save'`: (default: False): allows save of each plotted figure
      * `'savename'`: (default: img_{}.png): controls save filename, if "{}" are present in str, these characters will be auto-populated with the lowest integer that produces a unique filename
      * `'ax'`: (default: None): a handle for a specific matplotlib.axes object to be plotted on  
      * `'fig'`: (default: None): a handle for a specific matplotlib.figure object to be plotted on 
      * `'figsize'`: (default: (8,6)): a tuple declaring figure width and height
      * `'fs'`: (default: 18): font size, where applicable
    * Plot-specific postprocessing settings (overrides general plotting settings)
      * `'plot_auroc_options'`: `dict` of plot-specific options for `postprocessing.plot_auroc()`
          * `'linewidth'` (default `5`): line width of ROC curve
          * `'figsize'` (default `(8,7)`): a tuple declaring figure width and height
          * `'fdr_plot'` (default `0.01`): FDR line to plot on the ROC plot
      * `'plot_comparison_options'`: `dict` of plot-specific options for `postprocessing.plot_comparison()`
          * `'figsize'` (default `(8,6)`): a tuple declaring figure width and height
          * `'pos_color'` (default `'black'`): color of correct clonal matches
          * `'mixed1_color'` (default `'green'`): color of correct clonal matches by only first analysis method
          * `'mixed2_color'` (default `'#FFD870'`): color of correct clonal matches by only second analysis method
          * `'neg_color'` (default `'white'`): color of incorrect clonal matches
          * `'analysis'` (default `('MAD-HYPE', 'ALPHABETR')`): labels of each analysis method
          * `'legend'` (default True): allows display of legend on plot
      * `'plot_frequency_estimation_options'`: `dict` of plot-specific options for `postprocessing.plot_frequency_estimation()`
          * `'linewidth'` (default `3`): line width of frame surrounding plot
          * `'figsize'` (default `(6,6)`): tuple declaring figure width and height
          * `'colorbar'` (default `False`): allows display of a colorbar
          * `'xlim'` (default `False`): specify plot xlim boundaries (`False` allows auto-adjust)
          * `'ylim'` (default `False`): specify plot ylim boundaries (`False` allows auto-adjust)
      * `'plot_repertoire_options'`: `dict` of plot-specific options for `postprocessing.plot_repertoire()`
          * `'figsize'` (default `(10,5)`): tuple declaring figure width and height
          * `'pos_color'` (default `'black'`): color of correct clonal matches
          * `'neg_color'` (default `'white'`): color of incorrect clonal matches
          * `'legend'` (default `True`): allows display of legend on plot

    * Other postprocessing settings
      * `'fdr'`: (default: 0.01): false detection rate allowed when assigning predicting matches as true positives or true negatives
      * `'max_pairs'`: (default: 100000): maximum number of chain pairs accepted by the postprocessing functions; if the solver returns more than this value, low-scoring chain pairs are removed so that only this number of chain pairs are processed
      * `'reference'`: (default: False): flag to handle experimental data in which patient references are available, as seen in Howie et al, 2015.

    * Miscellaneous
      * `'silent'` (default: `False`): suppress messages to stdout

  * `madhype_options`: options specific to the MAD-HYPE solver
    * `'threshold'` (default: `0.1`): probability threshold for accepting a chain pair
    * `'fdr'` (default: `0.01`): false detection rate threshold for accepting a chain pair
    * `'prior_alpha'` (default: `2.0`): power-law constant for prior on clonal frequency
    * `'prior_match'` (default: `None`): prior probability that two chain pairs are a correct match
    * `'num_cores'` (default: `0`): number of cores to use (0 indicates all available cores, `None` turns off multiprocessing)

    * `'silent'` (default: `False`): suppress messages to stdout

  * `alphabetr_options`: options specific to the ALPHABETR solver
    * `'iters'` (default: `100`): number of well subsamples to perform
    * `'pair_threshold'` (default: `0.9`): cutoff for accepting a potential chain pair
    * `'dual_clones'` (default: `False`): run procedure for identifying dual clones
    * `'estimate_frequencies'` (default: `True`): estimate clonal frequencies
    * `'num_cores'` (default: `0`): number of cores to use (0 indicates all available cores, `None` turns off multiprocessing)
    * `'silent'` (default: `False`): suppress messages to stdout

## Additional information

See [madhype.simulation](https://github.com/OhEvolve/MAD-HYPE/wiki/madhype.simulation) for more information about options for simulating T cell populations and sequencing data.

See [madhype.postprocessing](https://github.com/OhEvolve/MAD-HYPE/wiki/madhype.postprocessing) for more information about postprocessing options.

See [madhype.analysis](https://github.com/OhEvolve/MAD-HYPE/wiki/madhype.analysis) for more information about solver-specific options for MAD-HYPE or ALPHABETR.