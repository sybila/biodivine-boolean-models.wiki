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

AEON currently supports three major Boolean network formats: `bnet`, `sbml`, and our own `aeon` format. All of these work by storing Boolean expressions of the network update functions. There are other less common formats, like `boolean-net`, that also use Boolean expressions and are reasonably easy to translate into the supported formats. As such, we do not consider these a priority at the moment. However, there is also the [BMA format](https://biomodelanalyzer.org/), which is actually fairly old at this point, but uses a substantially different paradigm to represent logic-based models: rational arithmetic expressions. Consequently, it has been rather difficult to translate between BMA and other common formats. Importantly, BMA seems to be still used and [new models](https://www.nature.com/articles/s41540-024-00337-5) are published in this format, hence it makes sense to consider it. Finally, some preliminary work has been done by the [`trap-mvn` Python package](https://github.com/giang-trinh/trap-mvn) to build an independent interpreter of the BMA expression language which suggests that this task is realizable. 

Overall, the implementation is expected to be broken down into the following subtask:
 * Introduce an internal data model for the BMA files, including (a) support for additional data items like layouts and regulations; (b) parser for the arithmetic expressions; (c) both XML and JSON serialization.
 * Re-implement the expression interpreter of `trap-mvn` in order to construct a logic table for each model update function.
 * Use binary decision diagrams or a similar mechanism to encode the logic table into Boolean expressions.

*Other considerations:* BMA models currently support both Boolean and multi-valued models. In theory, the process described above can be easily adapted to also incorporate Booleanization of multi-valued models (in BBM, this is currently facilitated by the bioLQM package). However, the initial version should focus on Boolean models and we may consider mutli-valued models as a secondary goal if we have enough time.

## BBM model catalog website

## Automated model meta-analysis

## Reproducible case-study notebooks

## Incorporation of recent models

## SCC decomposition in BBM/AEON

## Distribution of validated analysis data