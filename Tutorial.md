**[Work in progress]**

This tutorial will guide you through *postpb* usage by explaining each of the panels in the app and their main functions.   


### Traces
Here, parameter files from *Phylobayes* or *MrBayes* can be summarized (file name ending in `.trace` or `.p`). Upload 1–4 of trace files from mcmc chains that were run under identical options. Click through the tabs to access the different funtions. Use the sliders in the sidebar to adjust the options. Currently implemented:

**Global options for all tabs (in sidebar)**

* Upload and select which trace files to analyse
* Thinning interval [default: consider every 10th generation]
* burnin adjustment [default: 20% of shortest chain]
* Plot adjustments (size of plot area, size of lines & points)
* Download of all plots in single PDF

**XY tab**

* XY plots of all parameters over mcmc generation

**Violin tab**

* Violin plots of all parameters

**Density tab** 

* Density plots of all parameters

**Summary statistics tab**

* Various statistics for assessing convergence, stationarity, and mixing of chains
* Export in several formats


### Trees 
Here, tree samples obtained with *Phylobayes* or *MrBayes* can be analysed (file name ending in `.treelist` or `.t`). Typically, one would upload 2–4 tree sample files from mcmc chains run under identical options, although loading a single tree sample file is also possible. Click through the tabs to access the different funtions. Check the sidebar for options. Currently implemented:

**Global options for all tabs (in sidebar)**

* Upload and select which tree files to analyse
* Thinning interval [default: consider every 10th generation]
* Burnin adjustment [default: 20% of shortest chain]
* Select outgroup(s) for rooting, reroot with outgroup, midpoint, or unroot
* Highlighting taxa (three different colors)
* Formating of tree labels
* Plot adjustments (size of plot area, size of lines & points)
* Download of currently displayed tree plot

**Trees tab**

* Plot trees for chains side by side, browse through mcmc generations (can be animated) 

**Consensus tab**

* Consensus tree including branch lengths and posterior probabilities (pp)
* Collapse branches below interactively chosen pp
* Export in newick file format
* Interactively chose outgroup with mouse (experimental)

**Difference**

* Highlight conflicting nodes between consensus trees of all chains (requires at least 2 tree files)
 
**Pairwise Robinson-Foulds**

* Plot Robinson-Foulds distances of trees within and between chains over generation

**Bipartition support** 

* Posterior probabilities for any taxonomic group in posterior sample of trees. 


**RWTY** 

* Several plotting functions from the rwty package: autocorrelation, split frequencies, topology traces, and tree space. Please refer to the [package vignette](http://danwarren.net/plot-comparisons.html) and this [paper](https://doi.org/10.1093/gbe/evw171) for more information.