Here we explain what a typical log file looks like from Percolator RESET.
    
    (1) Version: 0+untagged.1.g5919ce4 
    (2) checkCPU: Linux-6.2.0-1018-azure-x86_64-with-glibc2.35 
    (3) 2023-12-27 04:25:43.135426 
    (4) Command used: /home/runner/work/Percolator-RESET/Percolator-RESET/percolator_RESET/__main__.py --overwrite T --get_psms T --get_all_psms T --initial_dir TailorScore --seed 1 ./data/test1/narrow_50.make-pin.pin ./data/test1/tide-index.peptides.txt
    Successfully read in arguments. 
    (5) Using seed: 1. 
    (6) Reading in search file(s). 
    (7) Reading in peptide list(s). 
    (8) Taking top 1 PSMs. 
    (9) Doing peptide-stem level competition. 
    (10) Dropping the features from training: enzInt, ExpMass, CalcMass. 
    (11) Conducting iterative SVM.
    (12) iteration: 0.
    (13) Observed power: 6427.
    (14) Mean cross-validation power: 1993.0.
    (15) Std cross-validation power: 12.256517540566824.
    iteration: 1.
    Observed power: 6477.
    Mean cross-validation power: 2012.3333333333333.
    Std cross-validation power: 65.15110641168472.
    iteration: 2.
    Observed power: 6605.
    Mean cross-validation power: 2102.6666666666665.
    Std cross-validation power: 53.10994884827763.
    iteration: 3.
    Observed power: 6679.
    Mean cross-validation power: 2098.3333333333335.
    Std cross-validation power: 49.54683530649449.
    iteration: 4.
    Observed power: 6706.
    Mean cross-validation power: 2104.6666666666665.
    Std cross-validation power: 77.46110134914312.
    (16) Final SVM feature coefficients: 
    deltLCn        1.403148
    deltCn         0.947015
    XCorr          2.411044
    TailorScore   -0.387586
    PepLen        -0.372273
    Charge2        0.083649
    Charge3       -0.083649
    lnNumDSP       0.363956
    dM             0.122857
    absdM         -0.930965
    intercept     -2.777102
    (17) Features that are constant are dropped. 
    (18) Reporting all PSMs within each mass-cluster associated to a discovered peptide. 
    (19) Elapsed time: 14.64 s
***
Explanation:
1. Version of Percolator RESET used.
2. CPU information.
3. Date and time.
4. Restates the command used.
5. Returns the seed used.
6. Search (pin) files are read in.
7. Target-decoy pairs are read in.
8. Percolator RESET filters for the top scoring PSM (in case more than the top 1 match is specified by the search).
9. Peptide-level or stem-level competition is then conducted.
10. Dropping features specified by `--remove` which by default includes enzInt, ExpMass, CalcMass.
11. Iterative SVM/Percolator is then conducted.
12. Iteration number.
13. The number of discoveries at the specified FDR threshold (`--FDR_threshold`) if we were to stop at this iteration.
14. The average number of discoveries among the _pseudo_ target peptides across each of the folds for the optimally chosen class weights.
15. The standard deviation of discoveries among the _pseudo_ target peptides across each of the folds for the optimally chosen class weights.
16. The feature weights of the final fitted SVM.
17. Features that are constant (the same value for each row) are removed from SVM training.
18. A message that appears when `--get_psms T` to notify the user that multiple PSMs to the same peptide with distinct delta-masses and variable modifications will be reported.
19. Total run time.