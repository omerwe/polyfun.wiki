Below we explain how to use the estimated prior causal probabilities with SuSiE and FINEMAP. We recommend using the script **run_finemapper.py**, which saves many of the preprocessing steps requires to perform fine-mapping (e.g. handling allelic flips between the summary statistics and reference genotypes). Alternatively, you can run SuSiE or FINEMAP directly with the prior causal probabilities computed by PolyFun, as described below.

## Using prior causal probabilities using the run_finemapper script
The script `run_finemapper` performs functionally-informed fine-mapping using methods like SuSiE or FINEMAP. It works seamlessly with PolyFun by taking input files created by `munge_polyfun_sumstats.py` or by PolyFun itself. The script takes an input a file with summary statistics and one of three LD data sources:
1. A plink file with genotypes from a reference panel
2. A bgen file with genotypes from a reference panel
3. A pre-computed LD matrix from the UK Biobank. We have made summary LD information for 2,763 3Mb-long regions spanning the entire genome freely available to download [here](https://data.broadinstitute.org/alkesgroup/UKBB_LD), for those wishing to fine-map UK Biobank data (see details below).

If you provide a plink or a bgen file, the script will compute an LD matrix using [LDstore](http://www.christianbenner.com), which must be installed on your system. The script can also cache LD matrices on disk, which can save substantial time and effort when re-analyzing the same data multiple times with different configurations (which always happens).

To run `run_finemapper` with SuSiE, you need to install [rpy2](https://rpy2.bitbucket.io/) and [the SuSiE package](https://github.com/stephenslab/susieR) on your system. To run it with FINEMAP, you need to install [the FINEMAP software](http://www.christianbenner.com) on your system. 

We will first show two use examples and then describe all the command line arguments in detail.

#### Example 1: Fine-mapping with genotypes from a plink file
```
mkdir -p LD_cache
mkdir -o output

python run_finemapper.py \
    --geno example_data/chr1 \
    --sumstats example_data/chr1.finemap_sumstats.txt.gz \
    --n 383290 \
    --chr 1 \
    --start 46000001 \
    --end 49000001 \
    --method susie \
    --max-num-causal 5 \
    --cache-dir LD_cache \
    --out output/finemap.1.46000001.49000001.gz \
    --ldstore <PATH_TO_LDSTORE_EXECUTABLE>
```
This command takes an input plink file (`example_data/chr1.bed`) and an input summary statistics file (corresponding to an analysis of n=383,290 individuals). The script performs fine-mapping in chromosome 1, in the locus spanning basepair positions 46000001-49000001, using SuSiE. It prints the output to the file `output/finemap.1.46000001.49000001.gz`, and saves the computed LD matrix in the directory `LD_cache`. The argument `--max-num-causal 5` tells SuSiE to assume that there are exactly 5 causal SNPs in the locus (the argument name is general, but for SuSiE it specifies an exact rather than a max number). Here are the first few lines of the output (seen with `zcat output/finemap.1.46000001.49000001.gz | head`):
```
CHR  SNP         BP        A1  A2  SNPVAR       Z             N       P            PIP          BETA_MEAN     BETA_SD      CREDIBLE_SET
1    rs2088102   46032974  T   C   1.70060e-06  1.25500e+01   383290  3.97510e-36  1.00000e+00  1.91941e-02   1.60994e-03  1
1    rs7528714   47966058  G   A   1.18040e-06  5.14320e+00   383290  2.70098e-07  1.00000e+00  1.84424e-02   1.60920e-03  4
1    rs870357    47912628  T   C   1.70060e-06  -3.85430e+00  383290  1.16061e-04  1.00000e+00  -1.61992e-02  1.60781e-03  3
1    rs7528075   47870271  G   A   1.18040e-06  4.40160e+00   383290  1.07456e-05  9.90661e-01  6.54552e-03   1.68805e-03  5
1    rs212968    48734666  G   A   1.70060e-06  -3.01130e+00  383290  2.60132e-03  9.51385e-01  -5.53938e-03  1.97850e-03  2
1    rs4511165   48293181  G   A   1.70060e-06  -1.18940e+00  383290  2.34282e-01  3.09750e-02  -1.24825e-04  7.52260e-04  0
1    rs3766196   47284526  C   A   6.93040e-06  -5.92360e-02  383290  9.52764e-01  8.78914e-03  1.51326e-05   2.18600e-04  0
1    rs12567716  48197570  T   C   1.18040e-06  2.14810e+00   383290  3.17058e-02  7.28725e-03  2.39232e-05   3.09911e-04  0
1    rs4927234   48384796  G   A   1.70060e-06  -7.59600e-01  383290  4.47494e-01  1.48081e-03  -1.52787e-06  7.26440e-05  0
```
Columns 1-9 describe the input summary statistics (and are based on data from the input files). The rows are sorted according to PIP in descending order. Columns 10-14 contain the following fields:
1. **PIP** - posterior causal probability
2. **BETA_MEAN** - posterior mean of causal effect size
3. **BETA_SD** - posterior standard deviation of causal effect size
4. **CREDIBLE_SET** - the index of the first (typically smallest) credible set that the SNP belongs to (0 means none).

#### Example 2: Fine-mapping with pre-computed summary LD information from the UK Biobank
To run this example you will need to download summary LD information that we pre-computed using N=337K unrelated British-ancestry individuals from the UK Biobank **(warning: This is a large download, requiring ~1GB of disk space)**. Ideally you should only do this when analyzinng UK Biobank individuals, or closely-matched British-ancestry individuals.
```
#download an LD matrix
mkdir -p LD_cache
mkdir -o output
mkdir -p LD_temp
cd LD_temp
wget https://data.broadinstitute.org/alkesgroup/UKBB_LD/chr1_46000001_49000001.npz
wget https://data.broadinstitute.org/alkesgroup/UKBB_LD/chr1_46000001_49000001.gz
cd ..

#run fine-mapper
python run_finemapper.py \
    --ld LD_temp/chr1_46000001_49000001 \
    --sumstats example_data/chr1.finemap_sumstats.txt.gz \
    --n 383290 \
    --chr 1 \
    --start 46000001 \
    --end 49000001 \
    --method susie \
    --max-num-causal 5 \
    --out output/finemap.UKB.1.46000001.49000001.gz
```




#### Overview of all command like arguments of run_finemapper
We now describe the command-lime arguments of `run_finemapper` in detail:
1. **--geno** - The name of a .bgen file, or the *prefix* of the name of a plink file (without the suffix .bed). `run_finemapper` will compute an LD matrix using the genotypes in this file. **Warning: this file should ideally contain genotypes of the same individuals used to generate summary statistics, or at least very closely matched individuals. Using an external reference panel in fine-mapping is strongly discouraged and can lead to severe false-positive results** (see [Benner et al. 2017 AJHG](https://www.cell.com/ajhg/fulltext/S0002-9297(17)30334-8), [Ulirsch et al. 2019 Nat Genet](https://www.nature.com/articles/s41588-019-0362-6) for an investigation of this issue).
2. **--ld** - Instead of --geno you can provide the prefix of the name of summary LD information file that we pre-computed using N=337K unrelated British-ancestry individuals from the UK Biobank (see example 2 above). For every such matrix you need two files: A .npz file with the actual LD matrix, and a .gz file with identities of the SNPs in the LD matrix. We have made LD matrices for 2,763 3Mb-long regions spanning the entire genome freely available to download [here](https://data.broadinstitute.org/alkesgroup/UKBB_LD/).
3. **--sumstats** - The name of a summary statistics file, which must include the columns `SNP`, `CHR`, `BP`, `A1`, `A2`, `Z` (z-score). This file can also include a column called `SNPVAR` that specifies prior per-SNP heritability. If it exists (and unless requested otherwise), `run_finemapper` will use this column to perform functionally-informed fine-mapping. We recommend using the output files of PolyFun as input sumstats files for `run_finemapper`.
4. **--n** - the sample size used to generate summary statistics. In case the summary statistics were computed with [BOLT-LMM](https://data.broadinstitute.org/alkesgroup/BOLT-LMM), we recommend specifying the [effective sample size](https://www.nature.com/articles/s41588-018-0144-6) (this quantity is automatically computed by `munge_polyfun_sumstats.py`).
5. **--chr** - the target chromosome to fine-map.
6. **--start**, **--end** - the start and end positions of the target locus to finemap (base pair coordinates).
7. **--method** - the fine-mapping method. `run_finemapper` currently supports only `--method susie`, but FINEMAP support is coming soon.
8. **--max-num-causal** - the max number of causal SNPs that can be modeled (for FINEMAP) or the exact number (for SuSiE).
9. **--cache-dir** - a directory that will cache LD matrices for future reuse. If not specified, LD matrices will be saved to a temp directory and deleted after the script terminates.
10. **--out** - the name of the output file.
11. **--ldstore** - the path of the [LDstore](http://www.christianbenner.com) executable on your system.
12. **--non-funct** - if specified, `run_finemapper` will perform non-functionally informed fine-mapping. In this case it does not require that the sumstats file has a column called `SNPVAR`.
13. **--verbose** - if specified, `run_finemapper` and the tools it runs will print more detailed output messages.
14. **--hess** - if specified, the prior causal effect size variance will be determined using a modified [HESS](https://www.sciencedirect.com/science/article/pii/S0002929716301483) procedure, as described in the PolyFun paper. Otherwise, the causal effect size variance will be estimated by SuSiE and/or FINEMAP.
15. **--sample-file** - if you provide a bgen file for `--geno`, you must also provide a SNPTEST2 sample file, like for other tools that use bgen data. This is a simple text file without a header and a single column that contains individual ids. If `--geno` is a plink file, you do not need to provide this argument. Please see the [LDstore website](http://www.christianbenner.com) for more information and examples.
16. **--incl-samples** - an optional text file without a header and with a single column that includes the ids of a subset of individuals to use in the LD matrix computation. This can be provided for both plink and bgen files. If not provided, all individuals will be used. Please see the [LDstore website](http://www.christianbenner.com) for more information and examples.
17. **--threads** - the number of CPU threads that LDstore will use to compute LD matrices (if not specified, use the max number of available CPU cores).

## Using prior causal probabilities in SuSiE directly
All you have to do is provide SuSiE the flag **prior_weights** with per-SNP heritability estimates from PolyFun (i.e., the contents of the column `SNPVAR`).

## Using prior causal probabilities in FINEMAP directly
This functionality is not implemented yet - please check back soon...
