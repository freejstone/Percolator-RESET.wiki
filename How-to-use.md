## Basic Usage

Percolator RESET may be implemented from the command line using the following format:

      python3 -m percolator_RESET [options] <search files> <target-decoy matchings>

This command will implements the Percolator RESET algorithm. The first input is a comma-separated list of the search file(s) in `pin` format to be used. The second input is a comma-separated list of the associated target-decoy matches in the format of tide-index (a list of target peptides in the first column, and a list of corresponding decoy peptides in the second column).

For a single decoy database, provide `<search files>` with just the single concatenated target-decoy search file and `<target-decoy matchings>` with the single target-decoy peptide list.

As an example:

      python3 -m percolator_RESET search_file1.txt peptide_list1.txt
  
In the case of using an extra decoy database, we need to provide 4 search files in `<search files>`: the two separate target search files and the two separate (concat = F) decoy search files. We also need to give the two target-decoy peptide lists in `<target-decoy matchings>`. Importantly, the two peptide lists need to be in order of the decoys provided. So if "_1" represents the first decoy database, and "_2" represents the second decoy database then:
      
`<search files> = 'target_1,target_2,decoy_1,decoy_2'`
`<target-decoy matchings> = 'peptide_list_1,peptide_list_2'`
  
As an example:
      
      python3 -m percolator_RESET target_file1.txt,target_file2.txt,decoy_file1.txt,decoy_file2.txt peptide_list_1.txt,peptide_list_2.txt
  ----------------------------------------------------------------------------------------------------------------------------------------------- 
## Usage without explicit target-decoy pairs

It is possible to run percolator RESET without explicitly pairing the targets and decoys together, thus alleviating the need for a peptide list.
  
For the single decoy database version of RESET:
      
      python3 -m percolator_RESET --pair F search_file1.txt
      
For the two decoy database version of RESET:
      
      python3 -m percolator_RESET --pair F --mult 2 search_file1.txt
      
The `--mult` option here is important since the module will infer that you only used one decoy database.
  
  -----------------------------------------------------------------------------------------------------------------------------------------------

## Examples

You can download some example search files to test the commands [here](https://www.dropbox.com/scl/fo/g7be8yqf6cbx6cexfgd3z/h?rlkey=bp89iq0mab48mwy75kwbliqtc&dl=0).

### Example 1

Try running the following from the command line:

      python3 -m percolator_RESET --get_psms T --initial_dir TailorScore ./test1/narrow_50.make-pin.pin ./test1/tide-index.peptides.txt

Here we are using the `pin` file `narrow_50.make-pin.pin` which was obtained using Tide-search against a concatenated target-decoy database. The file `tide-index.peptides.txt` contains the list of target-decoy pairs. Setting `--initial_dir TailorScore` allows us to initially define the positive training set for Percolator using the Tailor Scores. Setting `--get_psms T` allows us to rescore multiple PSMs that are matched to the same peptide that may have different variable modifications or delta-masses.

### Example 2

Try running the following from the command line:

      python3 -m percolator_RESET --pair F --score TailorScore --initial_dir TailorScore ./test2/narrow_50_sep.tide-search.target.pin,./test2/narrow_51_sep.tide-search.target.pin,./test2/narrow_50_sep.tide-search.decoy.pin,./test2/narrow_51_sep.tide-search.decoy.pin

Here we are using multiple `pin` files obtained from Tide-search using 1 target and 2 decoy databases separately. This will allow us to run the two-decoy database version of percolator RESET. Here we use `--score TailorScore` to indicate that we need to average the Tailor Scores in the two target `pin` files (since they differ depending on the decoy database used). We also use `--pair F` if we don't want to explicitly pair each target and decoy peptide. We also set `--initial_dir TailorScore` as before.

### Example 3

Try running the following from the command line:

      python3 -m percolator_RESET --reverse T ./data/test4/comet_open_top50.comet.pin

Here we are using a `pin` file obtained from using an open search with Comet. In this case, Comet reverses its target peptides to obtain corresponding decoys and so we can instead specify `--reverse T` to tell Percolator RESET how to pair the target and decoy peptides.

