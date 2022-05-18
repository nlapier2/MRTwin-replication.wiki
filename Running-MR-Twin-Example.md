## Here we detail the process required to run MR Twin on the demo data

### 1.After selecting a setting, you will need to edit the pipeline(located within plink_sims/clean):

There are three main files that drive this example and each must be edited

**submit_gwas.sh:**: 

* Change "path" to your local path to a copy of the plink_sims/files directory
* Change "setting" to the one of ps_1_null(No population structure, no causal effect), ps_2_null(Population structure, no causal effect), ps_2_alter(Population structure, causal effect)

**submit_ld_prune.sh:** 

* Change "path" to be your local path to a copy of the plink_sims/files directory
* Change "setting" to the one of ps_1_null(No population structure, no causal effect), ps_2_null(Population structure, no causal effect), ps_2_alter(Population structure, causal effect). "setting" must match the setting used in the above scripts.

**submit_mr_ext.sh:** 

* Change "path" to be your local path to a copy of the plink_sims/files directory
* Change "setting" to the one of ps_1_null(No population structure, no causal effect), ps_2_null(Population structure, no causal effect), ps_2_alter(Population structure, causal effect). "setting" must match the setting used in the above scripts.

### 2. You're ready to run our method!

**1.** Schedule a job to run submit_gwas.sh. This will have plink run "gwas" on our example data. Two files will be produced in gwas/gwas_combine_standard named "exposure.gwas.PHENO1.glm.linear" and "outcome.gwas.PHENO1.glm.linear". Please rename these files to "exposure.gwas.pheno.glm.linear" and "outcome.gwas.pheno.glm.linear" respectively.

**2.** Run submit_ld_prune.sh. This will perform filtering and LD pruning on the instrumental variable. The pruned instrumental variable will outputted in the folder "pruned"

**3.** Run submit_mr_ext.sh. This will run mr_trio and MR IVW. A results file will be created within the folder "results_ext". Feel free to compare your results to our example results in the "plink_sims/results" folder.
