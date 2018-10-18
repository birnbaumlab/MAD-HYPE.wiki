# Sequencing Data Representation

Sequencing data is represented as a `dict` that must, at a minimum, have the following key-value pairs:
  * `'well_data'`: a `dict` with key-value pairs:
    * `'A'`: a list of `N` lists, where `N` is the number of wells and each inner list contains an ID for each &alpha; chain sequenced in that well
    * `'B'`: a list of `N` lists, where each inner list contains an ID for each &beta; chain sequenced in that well
  * `'options'`: a `dict` with options used to generate the sequencing data. Required key-value pairs are:
    * `'num_wells'`: a tuple of the number of wells in each partition; for example, if all wells have the same number of cells (i.e. 1 partition), this should be a 1-tuple with the total number of wells.
    * `'cpw'`: a tuple of the number of cells per well in each partition. Its length should match that of `data['options']['num_wells']`
  * `'cells'` (optional): a list of cells in the format described below in "Cell Representation"
    * If included, this is used by some post-processing scripts to compute performance of the analysis, such as the number of correct and incorrect predicted chain pairs and the fraction of true chain pairs that were predicted.

Note that the &alpha; and &beta; chain IDs may be any hashable object (e.g. int, string). Overlap is allowed between &alpha; chain IDs and &beta; chain IDs.

## Variable cells per well

MAD-HYPE and ALPHABETR are both able to analyze experiments which contain variable cells per well. We call a set of wells with the same number of cells/well a *partition*, and each experiment may have any number of partitions each with different numbers of cells/well. An experiment may also have only a single partition, which means that every well was given the same number of cells. To describe this setup, both `data['options']['num_wells']` and `data['options']['cpw']` are tuples describing the number of wells and number of cells/well in each partition.

`data['options']['num_wells']` and `data['options']['cpw']` must have the same length. Additionally, the order of num_wells and cpw are not commutative; that is, if num_wells = (36,60) and cpw = (100,1000), the first 36 elements of well_data['A'] and well_data['B'] will be analyzed as though there are 100 cells/well, and the subsequent 60 elements will be analyzed under 1000 cells/well.

# Cell Representation

Cells are represented as 2-tuples, where the first element is a tuple of &alpha; chain IDs and the second a tuple of &beta; chain IDs. For example, a cell with a single &alpha; chain (ID='a1') and a single &beta; chain (ID='b1') would be represented as:

` (('a1',), ('b1',)) `

A dual T cell with two &alpha; chains and a single &beta; chain might be represented as:

` (('a1','a2'), ('b1',)) `

Note that chain IDs may be any hashable object. All chain IDs produced by `generate_cells()` are `int`s, but when creating cell populations manually it may be convenient to use `string` chain IDs (for example, corresponding to the chain's DNA sequence).
