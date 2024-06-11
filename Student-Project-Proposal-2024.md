## Python API

Currently, BBM data need to be manually downloaded and managed by anyone that intends to use it. In the bioinformatics community, it is a common practice to prepare wrappers/packages that allow easier access to the datasets (for example, see [CellCollective API](https://github.com/cellcollective/ccapi), [Dorothea](https://bioconductor.org/packages/release/data/experiment/html/dorothea.html), or [PathwayCommons](https://www.pathwaycommons.org/)). Our goal is to develop a Python package with similar functionality for BBM. This Python package will be integrated into the [CoLoMoTo Jupyter notebook](https://colomoto.github.io/colomoto-docker/README.html) which is the industry standard environment for analysis of logic-based biological models.

In particular, the Python package should be at least able to:
 * Retrieve latest versions of models from the online repository.
 * Retrieve historical model versions based on the BBM "edition".
 * Retrieve models in different formats (`bnet`, `aeon`, `sbml`, or already parsed AEON `BooleanNetwork` object).
 * For models with inputs (source nodes), provide versions with fixed inputs, free inputs, or randomly sampled inputs.
 * Cache the models locally to reduce bandwidth requirements.
 * Retrieve individual models (by ID), or in bulk.

Furthermore, in relation to the other project goals, we would also like to consider the following integrations:
 * Retrieve pre-computed results for known analysis workflows (attractors, trap spaces, etc.) in a suitable format.
 * Search for model instances based on annotation data or variable names.

*Other considerations:* While the R language is also widely used in bioinformatics, as of late, it appears to be rarely used in logic-based modeling. As such, we currently only intend to provide a Python API for BBM, but may consider other wrapper libraries in the future based on language popularity.

## BMA model format

## BBM model catalog website

## Automated model meta-analysis

## Reproducible case-study notebooks

## Incorporation of recent models

## SCC decomposition in BBM/AEON

## Distribution of validated analysis data