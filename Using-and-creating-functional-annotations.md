# Using and creating functional annotations
You can either download existing functional annotation files, or create your own:

### Downloading existing functional annotation files
We provide [functional annotations for ~19 million UK Biobank imputed SNPs with MAF>0.1%, based on the baseline-LF 2.2.UKB annotations](https://data.broadinstitute.org/alkesgroup/LDSCORE/baselineLF_v2.2.UKB.polyfun.tar.gz) **(WARNING: this is a large download, requiring 30GB)**. This is a broad set of coding, conserved, regulatory and LD-related annotations, based on [Gazal et al. 2018 Nat Genet](https://www.nature.com/articles/s41588-018-0231-8) and
described in Supplementary Table 1 of [Weissbrod et al. 2019 bioRxiv](https://www.biorxiv.org/content/10.1101/807792v2).

### Creating your own annotations
You can easily create your own annotations. The only requirement is to create 22 files (one for each chromosome), each containing columns for CHR, BP, SNP, A1, A2 and arbitrary other columns representing your annotations. These files can be either .parquet or .gz files (we recommend using .parquet files).
<br>
To see an example file, type the following commands from within python:
```
import pandas as pd
df = pd.read_parquet('example_data/annotations.22.annot.parquet')
print(df.head())
```
The output should be:
```
           SNP  CHR        BP A1 A2  ...  Conserved_LindbladToh_common  Conserved_LindbladToh_lowfreq  Repressed_Hoffman_common  Repressed_Hoffman_lowfreq  base
0  rs139069276   22  16866502  G  A  ...                             0                              0                         1                          0     1
1   rs34747326   22  16870173  A  G  ...                             0                              0                         0                          1     1
2    rs4010550   22  16900134  G  A  ...                             0                              0                         0                          0     1
3    rs5994099   22  16905044  G  A  ...                             0                              0                         0                          1     1
4   rs59750689   22  16936369  T  C  ...                             0                              0                         1                          0     1
```


After creating these files, you should compute LD-scores for these annotations (one file for each chromosome). You can do this using the script `compute_ldscores.py`. Here is a use example for chromosome 1:
```
mkdir -p output

python compute_ldscores.py \
  --bfile example_data/reference.1 \
  --annot example_data/annotations.1.l2.ldscore.parquet \
  --out output/ldscores_example.parquet
```
Here, `--bfile` is the prefix of a plink .bed file of a reference panel with chromosome 1 SNPs, `--annot` is the name of an annotations file, and `--out` is the name of an output file.  The script also accepts a `--keep <keep file>` parameter to use a subset of individuals for faster computation. This script accepts annotations in either .parquet or .gz format (parquet is much faster). Please note that you can also use S-LDSC to compute LD-scores. However, S-LDSC requires python 2 and does not use the columns A1, A2 in the LD-score and annotation files.
