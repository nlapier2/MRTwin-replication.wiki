## Here we detail the process required to run MR Twin on the example data in the main directory.

### 1.After selecting a setting, you will need to edit the real_data_ukbb pipeline:

Note: Here SETTING is your chosen folder from the example directory and PATH is the path to you working directory

**submit_gwas.sh:** 

                        Change paths for dircp to "PATH/plink_sims/files/SETTING/external" and bfile to "PATH/plink_sims/files/SETTING/external/external.X"

**submit_ld_prune.sh:**

                        Change --bfile parameter to "PATH/plink_sims/files/SETTING/external/external.X".

                        Change --gwas_thresh to an adequate pruing threshold (i.e. Bonferroni correction: .05/50).

**submit_mr_ext.sh:** 

                      Change trio_dir to "PATH/plink_sims/files/SETTING/"

                      Change trio_dir to "PATH/plink_sims/files/SETTING/trios/" and --triofile to "${trio_dir}trios.txt"

                      Change parameters to make_mrtwin_infile.py call to match the names within the folders.

### 2.Add expected files and directories to working directory:

**Create directories:**

            gwas/ with a subfolder gwas_combine_standard

            pruned/

            intermediate_ext/

            results_ext/

**Create files:**

            In working directory, create pheno.txt w/ two lines with the form: "outcome \n exposure"

            In your main directory create prune_exposure.txt w/ one line with the form: "exposure"

            In your main directory create full_exposures.txt w/ one line with the form: "exposure"

            In your main directory create full_outcomes.txt w/ one line with the form: "outcome"

### 3. You're ready to run our method!

**1.** Run submit_gwas.sh. This will have plink run "gwas" on our example data. Two files will be produced in gwas/gwas_combine_standard names "exposure.gwas.PHENO1.glm.linear" and "outcome.gwas.PHENO1.glm.linear". Please rename these to "exposure.gwas.pheno.glm.linear" and "outcome.gwas.pheno.glm.linear"

**2.** Run submit_ld_prune.sh. This will perform filtering and LD pruning on the instrumental variable. This will create two files in the folder "pruned"

**3.** Run submit_mr_ext.sh. This will run mr_trio, IVW, EGGER, MEDIAN along with the Brumpton MR trio method. A text file with the results will be created within the folder "results_ext"
