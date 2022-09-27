Here we detail the process required to run MR-Twin on the demo data.

### Simple Example

In the simple/ directory, there are five files representing inputs to MR-Twin. These contain the external effect sizes (betas) and standard errors and the parents of the parents and children in the trios.

To run MR Twin on this data, simply run the following from the demo/ directory:

```python scripts/run_mrtwin_real_data.py --basename simple/exposure---outcome```

or

```./run_simple.sh```

You may need to change the permissions on the bash script to run it. You may wish to examine the input files and the script in the line above to see how you'll need to format your data and pass it into MR-Twin.

### Full Example

In order to provide an example of how to run a GWAS and generate input files for MR-Twin based on Plink files, we have another demo called full_example/. In full_example/files/, there are example files for external and trio data under three different settings: ps_1_null(No population structure, no causal effect), ps_2_null(Population structure, no causal effect), ps_2_alter(Population structure, causal effect). To run the full example, which requires Plink, run the following from the demo/ directory:

```./run_full_example.sh```

Briefly, given some simulated external genotypes, trio genotypes, and phenotypes that we provide, the pipeline runs a GWAS via Plink linear regression, LD prunes the results, gathers the significant variants, prepares the MR-Twin input files, and runs MR-Twin.

You can change the setting tested in the script above at the indicated line. You may wish to examine the pipeline and its scripts to get a sense of the workflow.

### Expected Results

For the simple example or ps_2_null in the full example (which are the same thing), your results should be similar to:

```{'MR Estimate': '6.04e-01', 'MR std. error': '1.12e-01', 'MR t-statistic': '5.41e+00', 'MR p-value': '1.57e-04', 'MR Twin p-value': '4.55e-01'}```

For ps_1_null in the full example, your results should be similar to:

```{'MR Estimate': '1.24e-01', 'MR std. error': '9.69e-02', 'MR t-statistic': '1.28e+00', 'MR p-value': '2.25e-01', 'MR Twin p-value': '6.24e-01'}```

For ps_2_alter in the full example, your results should be similar to:

```{'MR Estimate': '8.19e-01', 'MR std. error': '1.35e-01', 'MR t-statistic': '6.08e+00', 'MR p-value': '3.90e-05', 'MR Twin p-value': '9.90e-03'}```

MR Estimate, MR std. error, MR t-statistic, and MR p-value are all results from running standard MR-IVW on the external betas and standard errors. These results reflect that neither method generates a false positive when there is one population i.e. no population structure (ps_1_null), MR-IVW generates a false positive when there are two populations in a null setting (ps_2_null), and both methods generate a true positive in the alternate setting i.e. true nonzero causal effect (ps_2_alter).