Percolator RESET returns files with names of the form file_root.content.ext, where file_root is provided by the user, content indicates the contents of the file, and ext indicates the file type. The file file_root.peptides.txt is always returned. 

The different possible files are:
* `file_root.peptides.txt`: the discovered peptides.
* `file_root.decoy_peptides.txt`: the estimating decoy peptides (above the FDR threshold) and the training decoy peptides. This file is reported when `--report_decoys T`.
* `file_root.psms.txt`: for each discovered peptide, we report the best scoring PSMs with distinct delta-mass or variable modification. This file is reported when `--get_psms T`.


Each file always returns the columns in the input `pin` file(s). In addition there are the columns:
* `SVM_score`: the predicted score using Percolator.
* `originally_discovered`: only found in `file_root.psms.txt`, it indicates whether each PSM was responsible for discovering the peptide in `file_root.peptides.txt`.
* `above_threshold`: only found in `file_root.psms.txt`, it indicates whether each PSM is above the score threshold that determines the list of discovered peptides.
* `estimating_decoy`: only found in `file_root.decoy_peptides.txt`, it indicates whether the decoy peptide was an estimating decoy.
* `training_decoy`: only found in `file_root.decoy_peptides.txt`, it indicates whether the decoy peptide was a training decoy.