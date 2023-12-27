# Welcome to the Percolator-RESET wiki!

## Introduction

Percolator RESET (REScoring via Estimating and Training) is a post-processor used to increase the number of peptide discoveries in MS/MS database searches. Percolator RESET implements the [Percolator](https://github.com/percolator/percolator) algorithm while maintaining rigorous theoretical false discovery rate (FDR) control. They key idea is that, rather than using the entire set of decoys wins for both training and
estimating, a random subset of decoys is chosen for each task. One subset is used to train the Percolator algorithm which utilizes a host of feature information to separate correctly identified peptides from incorrect ones, while the other decoy set is used for controlling the FDR.