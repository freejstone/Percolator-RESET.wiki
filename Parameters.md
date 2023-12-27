Percolator RESET supports the following input parameters:

### General parameters:
* `--FDR_threshold <float>`: The FDR threshold. Default = 0.01.
* `--seed <int>`: Random seed. Default = int(datetime.now().timestamp()).
* `--remove <str>`: A comma-separated list of features to remove prior to SVM trainings. Default = 'enzInt'.
* `--pair <T/F>`: A boolean determining whether explicit head-to-head competition using target-decoy pairing should be used. If True, a peptide-list of target-decoy pairs is to be required unless `--reverse T`. Default = T.
* `--reverse <T/F>`: For Comet, a boolean indicating whether decoy peptides are obtained by reversing the target peptides (keeping C-terminal fixed). If T, peptide pairing can be done without a user supplied peptide list. Default = F.
* `--initial_dir <str>`: A string indicating which column will be the initial direction that defines the positive set for training Percolator as well as dynamic-level competition. Default = 'XCorr'.
* `--mult <int>`: The number of decoy databases used (this is usually inferred from the number of search files given but can be overidden if a single search file is provided but mult = 2 is required). Default = None.
* `--p_init <float>`: The proportion of decoys to use as the training decoy set. Typically 0.5 empirically performs the best. Default = 0.5.
* `--score <str>`: A comma-separated list of calibrated scores that need averaging for the two-decoy database version of RESET (the same target PSM may have different scores depending on the decoy database used). Default = ''.
* `--dynamic_competition <T/F>`: A boolean determining whether dynamic competition is first required. If not, it is assumed that the competition has been completed externally. If False, only a single search file in pin format is required. Default = T.

### Percolator/SVM training:
* `--folds <int>`: The number of folds for determining the class weights via cross validation. Default = 3.
* `--total_iter <int>`: The number of SVM training iterations. Default = 5.
* `--train_FDR_threshold <float>`: The FDR threshold used to define positive training set. Default = 0.01.

### Input/Output:
* `--output_dir <str>`: The path to the output directory. Default = '.'
* `--report_decoys <T/F>`: A boolean indicating whether you would like the estimating decoys to be printed as well. Default = T.
* `--file_root <str>`: The name of the file root when outputting results. Default = 'FDR_percolator'.
* `--overwrite <T/F>`: A boolean determining whether Percolator RESET should overwrite the present files in the directory. Default = F.
* `--get_psms <T/F>`: Prints out the relevant psms with distinct delta masses/variable mods associated with the discovered peptides. Default = F.
* `--isolation_window <str>`: A comma-separated pair of numbers that describe the lower and upper isolation window. used for when get_psms = T. Default = 2,2.
    
    
    
    
    
    