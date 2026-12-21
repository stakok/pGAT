# Probabilistic Logic Graph Attention Networks for Reasoning

**DL4G@WWW 2020 — Deep Learning for Graphs Workshop**  
Companion Proceedings of the Web Conference 2020 · Taipei, Taiwan · Pages 669–673

**Authors:** [L Vivek Harsha Vardhan](https://github.com/Harsha2399)<sup>∗</sup>,
[Guo Jia](https://github.com/guojiapub)<sup>∗</sup>, and
[Stanley Kok](https://github.com/stakok)

School of Computing, National University of Singapore  
<sup>∗</sup> Equal contribution

[Paper (PDF)](https://www.comp.nus.edu.sg/~skok/papers/vardhanetal20.pdf) |
[ACM Digital Library](https://doi.org/10.1145/3366424.3391265) |
[Usage and citation](https://github.com/stakok/pGAT/blob/master/pGAT/README.md#usage)

## Overview

This repository contains the official implementation of **pGAT**, our
model for predicting missing links in knowledge graphs by combining
graph attention with probabilistic logic.

Suppose a graph records that Maya was born in Lyon and that Lyon is in
France. How much evidence does this give us for the missing link
`(Maya, citizen of, France)`?

Birthplace is only a clue. A **Markov logic network** learns how much
weight to give this rule. A **graph attention network** learns which
other connections in the graph matter for the prediction.

## Key Contributions

- **Learning rules from the graph.** We search the observed links for
  four types of rules covering composition, symmetry, inverse relations,
  and subrelations. Each rule has a learned weight that reflects how
  strongly it supports a prediction.
- **Joint training.** We use variational expectation–maximization (EM).
  In the E-step, the graph attention model estimates the probabilities
  of missing links. In the M-step, we update rule weights using observed
  and inferred links. High-confidence predictions from the rules become
  new training examples for the graph attention model.
- **Benchmark results.** pGAT achieved a filtered mean reciprocal rank
  (MRR) of **0.457** on FB15K-237 and **0.459** on WN18RR. KBAT, the
  graph attention model we built on, scored **0.431** on each dataset
  ([Table 1](https://www.comp.nus.edu.sg/~skok/papers/vardhanetal20.pdf#page=3)).


The folder ```mln``` gives an implementation of the Markov logic network, in which four rule patterns are considered, including the composition rule, symmetric rule, inverse rule and subrelation rule.

Since the MLN module is written in C++, we need to compile the MLN codes before running the program. To compile the codes, we can enter the ```mln```  folder and execute the following command :
```
g++ -O3 mln.cpp -o mln -lpthread
```
Afterwards, we can run pGAT by using the script ```run.py``` in the main folder. You can set the required hyperparameters in ```run.py```.
Data --> https://github.com/deepakn97/relationPrediction/tree/master/data

During training, the program will create a saving folder in ```record``` to save the intermediate outputs and the results, and the folder is named as the time when the job is submitted.

Please consider citing the following paper if you find our codes helpful. Thank you!
```
@inproceedings{10.1145/3366424.3391265,
author = {Harsha Vardhan, L Vivek and Jia, Guo and Kok, Stanley},
title = {Probabilistic Logic Graph Attention Networks for Reasoning},
year = {2020},
isbn = {9781450370240},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
url = {https://doi.org/10.1145/3366424.3391265},
doi = {10.1145/3366424.3391265},
abstract = {Knowledge base completion, which involves the prediction of missing relations between entities in a knowledge graph, has been an active area of research. Markov logic networks, which combine probabilistic graphical models and first order logic, have proven to be effective on knowledge graph tasks like link prediction and question answering. However, their intractable inference limits their scalability and wider applicability across various tasks. In recent times, graph attention neural networks, which capture features of neighbouring entities, have achieved superior results on highly complex graph problems like node classification and link prediction. Combining the best of both worlds, we propose Probabilistic Logic Graph Attention Network (pGAT) for reasoning. In the proposed model, the joint distribution of all possible triplets defined by a Markov logic network is optimized with a variational EM algorithm. This helps us to efficiently combine first-order logic and graph attention networks. With the goal of establishing strong baselines for future research on link prediction, we evaluate our model on various standard link prediction benchmarks, and obtain competitive results.},
booktitle = {Companion Proceedings of the Web Conference 2020},
pages = {669–673},
numpages = {5},
keywords = {Knowledge graphs, Link prediction, Graph attention networks, Markov logic networks},
location = {Taipei, Taiwan},
series = {WWW '20}
}
}
```
