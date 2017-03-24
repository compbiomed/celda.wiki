## Original Pipeline Output
Specifically, for the cell-gene clustering model:

| Variable| Description |
| --- | --- |
| z | Gene cluster assignments from the final iteration of Gibbs sampling |
| complete.z | History of gene cluster assignments across all iterations of Gibbs |
| z.stability | [0,1] measure of stability for the gene clustering chain |
| complete.z.stability | History of z.stability over all iterations of Gibbs sampling |
| z.prob | Probability of each cluster assignment |
| y | Cell cluster assignments from the final iteration of Gibbs sampling |
| complete.y | History of cell cluster assignments across all iterations of Gibbs |
| y.stability | [0,1] measure of stability for the cell clustering chain |
| complete.y.stability | Historyof y.stability over all iterations of Gibbs sampling |
| completeLogLik | Log-likelihood of all gene and cell cluster assignments over all iterations of Gibbs sampling |
| finalLogLik | Log-likelihood of final gene and cell cluster assignments  |


## Object Design for Output