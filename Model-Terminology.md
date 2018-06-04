The **celda** package is a reference implementation for several Bayesian hierarchical models useful for clustering single cell RNA-seq data. Our group uses specific terminology in reference to the data being modeled and to parts of the models themselves, which is outlined below. Issues, questions, and code contributions should use the terminology below:

1. **_Cell Population:_** a specific cluster of cells; one cell cluster label amongst those returned from celda_C / celda_CG
2. **_Gene Module:_** a specific cluster of genes; one gene cluster amongst those returned from celda_G / celda_CG