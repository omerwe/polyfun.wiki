PolyPred leverages fine-mapping to improve trans-ethnic polygenic risk scores, by estimating causal rather than tagging SNP effect sizes. PolyPred consists of four stages:

1. Genome-wide fine-mapping using PolyFun (which also estimates causal effect sizes)
2. Computing a PRS using another method (e.g. [BOLT-LMM](https://alkesgroup.broadinstitute.org/BOLT-LMM/BOLT-LMM_manual.html) or [SBayesR](https://cnsgenomics.com/software/gctb)).
3. Linearly combining the effect sizes of PolyFun and the other method, using a small training set from the target cohort
4. Computing PRS in the target population, using the combined SNP effect sizes.

We now explain each step in detail.

# 1. Genome-wide fine-mapping using PolyFun
This step performs fine-mapping in each locus in the genome, using PolyFun. Please read the [PolyFun documentation](https://github.com/omerwe/polyfun/wiki/3.-Functionally-informed-fine-mapping-with-finemapper) for details. Here is a brief end-to-end example that you can try out:
```
mkdir -p output

#created munged sumstats
python munge_polyfun_sumstats.py \
    --sumstats polypred_example/bolt.sumstats.txt.gz \
    --out output/bolt.sumstats.munged.parquet \
    --n 337491

#create fine-mapping jobs
python create_finemapper_jobs.py \
    --sumstats output/bolt.sumstats.munged.parquet \
    --n 337491 \
    --method susie \
    --non-funct \
    --max-num-causal 2 \
    --out-prefix output/polyfun_output \
    --jobs-file output/jobs.txt 
    
#run each and every fine-mapping job (could take several hours or more)
bash output/jobs.txt 

#aggregate all of the results
python aggregate_finemapper_results.py \
    --out-prefix output/polyfun_output \
    --sumstats polypred_example/bolt.sumstats.munged.parquet \
    --out output/polyfun_output.agg.txt.gz \
    --adjust-beta-freq
```

The first step creates munged sumstats; the second step creates fine-mapping job commands (one per locus); The third step runs each and every fine-mapping job; and the last step aggregates the results. The third step could take a long time. Users with access to a computer cluster can parallelize this step by invoking each step (each line in `output/jobs.txt `) as a separate job.  Please read the [PolyFun documentation](https://github.com/omerwe/polyfun/wiki/3.-Functionally-informed-fine-mapping-with-finemapper) for further details.

